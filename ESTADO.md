# ESTADO -- o repo e a sessao agora

_Gerado por `bin/relato.sh` (timer de 5 min). **Sem nome e sem CPF**: passa pela mesma raspagem do
RELATO, com a lista de nomes do banco como autoridade._

**Medido em 22/12/2026 03:24:56.**

| | |
|---|---|
| `HEAD` local | `dda8a96ff RELATO: cinco dias da comp 12 com a saida de depois da meia-noite no dia seguinte, a conferir no DIFF da DIA` |
| `origin/main` | `719b74cfe BACKLOG+RELATO+PROMPTS: ORDEM-VIVA-0412-1830 (aval FIM-DAS-FERRAMENTAS-0412-1830) -- espinha RAMO2, DIA, RAZAO, E4B, RESOLVER-F1, OS6-BOTAO; congelam DISJUNTOR-B3-TARDIO, ACORDA F2, LEIS-NA-VOLTA, GRADE-FONTE-EM-DADOS` |
| commits a subir (`ahead`) | **2229** |

## Disco (VIGIA-DISCO-V2-2611)

**DISCO: AVISO (>= 75%)** -- `/` em **79%** (247.6G usados, 66.0G livres, /dev/vda2)
- volume do Postgres de prod (`saas_db:/var/lib/postgresql/data`): 79% em /dev/vda2 -- **mesmo dispositivo do `/`**: o disco do cliente e este
- tendencia: desde a medida anterior +0.3G em 5 min; desde ~1 h +0.8G em 60 min
- 5 maiores (medidos ha 47 min, **PARCIAL**: algum `du` falhou): worktrees/copias wt-* 75.7G, outras copias/pastas em ~ 26.2G, codex_ws (copias de leitura) 22.7G, tmp do Code (/tmp/claude-*) 21.2G, ~/.codex (sessoes e estado do Codex) 20.8G; nao atribuido 29.3G
- retencao (ultima passada ha 49 min): df antes 79 (246.9G); codex_ws remove 0 (0.0G); tmp_code 0.0G; codex_ses 4.0G; logs_suite gzip-teto 0 (0.0G); docker prune 0 (0.0G); esteira 6.0G; volumes_orfaos 44; df depois 79 (247.0G)
- limiares: 75% AVISO, 85% PAREI: ! DISCO. Limpeza: `bin/retencao_disco.py`, por produtor.
- fotografia de ha 1 min (`logs/disco/linha.md`, gravada pelo `bin/relato.sh`)

## Suite por impacto

Inteiras por pouso, antes × depois — nao sei (faltam recibos em logs/suites.log).

## Raias

- **diff-ramo2-c2t-085210** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **594.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/diff-ramo2-c2t-085210.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **diff-ramo2-obra-062726** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **597.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/diff-ramo2-obra-062726.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **mut01** (`(detached)`) -- **SEM AGENTE**
  - 39 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **121.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/mut01.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **red_exp_c7_base** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **383.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/red_exp_c7_base.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **red_exp_c7_cura** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **378.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/red_exp_c7_cura.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ab1-diag** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ab1-diag.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ab1-rec-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ab1-rec-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ab1-rec-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ab1-rec-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ab2-rec-a** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ab2-rec-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ab2-rec-b** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ab2-rec-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ab3-rec-a** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **41.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ab3-rec-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ab3-rec-b** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **41.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ab3-rec-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ab4-rec-a** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ab4-rec-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ab4-rec-b** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ab4-rec-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-abono-diff-ja10b-0504** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-abono-diff-ja10b-0504.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-aval-conferido-no-censo** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **286.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-aval-conferido-no-censo.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-bo-rotulo-juncao-rd5** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-bo-rotulo-juncao-rd5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-c64-t12** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 8 arquivo(s) sujo(s), commit a frente ha **88.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-c64-t12.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-rotulo-fila-do-verif-c6-185800** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **57.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-rotulo-fila-do-verif-c6-185800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-rotulo-fila-do-verif-rf2-024700** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **48.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-rotulo-fila-do-verif-rf2-024700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-rotulo-fila-do-verif-rf2-052353** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-rotulo-fila-do-verif-rf2-052353.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bo-rotulo-fila-do-verif-rf2-112234** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **39.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bo-rotulo-fila-do-verif-rf2-112234.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bug-orfao-com-par-003657** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **50.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bug-orfao-com-par-003657.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bug-orfao-com-par-004941** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **50.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bug-orfao-com-par-004941.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bug-orfao-com-par-081200** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bug-orfao-com-par-081200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bug-orfao-com-par-182300** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **56.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bug-orfao-com-par-182300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bug-orfao-com-par-225202** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **52.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bug-orfao-com-par-225202.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bug-orfao-com-par-231628** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **52.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bug-orfao-com-par-231628.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-bug-orfao-com-par-232740** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **51.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-bug-orfao-com-par-232740.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-010943** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-010943.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-033200** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **47.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-033200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-040200** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **47.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-040200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-041840** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-041840.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-043332** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-043332.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-122918** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **38.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-122918.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-141325** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **36.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-141325.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-142600** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-142600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-142700** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-142700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-151912** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **35.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-151912.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-164647** (`(detached)`) -- **SEM AGENTE**
  - 14 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **34.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-164647.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-165100** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **55.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-165100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-174200** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **55.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-174200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-182743** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **32.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-182743.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-competencia-paga-um-juiz-195854** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-competencia-paga-um-juiz-195854.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-desligado-porta-do-chamado-170518** (`raia/desligado-porta-170518`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **546.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-desligado-porta-do-chamado-170518.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-011134** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **19.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-011134.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-033800** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **47.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-033800.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-044737** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-044737.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-074844** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **18.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-074844.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-074846** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **5.6 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-074846.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-074848** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **17.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-074848.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-113302** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **5.6 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-113302.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-131015** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **62.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-131015.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-142100** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-142100.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-194619** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **55.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-194619.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-215556** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-215556.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-220815** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.9 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-220815.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-da-batida-juiz-unico-223234** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.7 h**
  - sem declaracao em `logs/raias/wt-codex-dia-da-batida-juiz-unico-223234.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-fila-abandono-competencia-050546** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-fila-abandono-competencia-050546.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-fila-abandono-competencia-061541** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-fila-abandono-competencia-061541.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-fila-abandono-competencia-094835** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-fila-abandono-competencia-094835.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-dia-fila-abandono-competencia-144533** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **36.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-dia-fila-abandono-competencia-144533.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-entrada-de-obra-1112-1620-013027** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **49.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-entrada-de-obra-1112-1620-013027.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-entrada-de-obra-1112-1620-160000** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **59.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-entrada-de-obra-1112-1620-160000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-entrada-de-obra-1112-1620-192057** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-entrada-de-obra-1112-1620-192057.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-023606** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **48.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-023606.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-045941** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-045941.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-074643** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **19.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-074643.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-084849** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **18.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-084849.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-100428** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **40.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-100428.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-103523** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **40.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-103523.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-104332** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **35.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-104332.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-141717** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **84.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-141717.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-144400** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **83.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-144400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-154853** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **59.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-154853.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-162900** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **58.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-162900.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-164000** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-164000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-164033** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-164033.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-185200** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **56.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-185200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-191605** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **56.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-191605.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-193551** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-193551.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-211244** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **54.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-211244.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-esmeril-da-fabrica-212237** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **50.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-esmeril-da-fabrica-212237.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folga-trabalhada-resolve-000409** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **53.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folga-trabalhada-resolve-000409.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folga-trabalhada-resolve-000638** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folga-trabalhada-resolve-000638.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folga-trabalhada-resolve-180200** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folga-trabalhada-resolve-180200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folga-trabalhada-resolve-185300** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folga-trabalhada-resolve-185300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-folga-trabalhada-resolve-220835** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **53.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-folga-trabalhada-resolve-220835.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-090652** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-090652.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-100950** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-100950.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-111934** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **14.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-111934.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-115143** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **63.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-115143.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-121816** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-121816.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-131717** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **61.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-131717.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-142900** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-142900.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-150724** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **35.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-150724.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-162516** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **34.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-162516.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-164200** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-164200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-164742** (`(detached)`) -- **SEM AGENTE**
  - 14 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **34.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-164742.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-220112** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.5 h**
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-220112.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-220158** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.3 h**
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-220158.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-intervalo-pre-assinalado-contrato-220310** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **76.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-intervalo-pre-assinalado-contrato-220310.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-limpeza-3-origem-1212-2010-231653** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **76.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-limpeza-3-origem-1212-2010-231653.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-lote-conhece-a-irma-082411** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **15.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-lote-conhece-a-irma-082411.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-motor-221052** (`raia/codex-motor-221052`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **599.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-motor-221052.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-noturno-nao-apurado-082411** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **16.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-noturno-nao-apurado-082411.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o121-001215** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.6 h**
  - sem declaracao em `logs/raias/wt-codex-o121-001215.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o121-214828** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.9 h**
  - sem declaracao em `logs/raias/wt-codex-o121-214828.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o121-223234** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.5 h**
  - sem declaracao em `logs/raias/wt-codex-o121-223234.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o121-225453** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.1 h**
  - sem declaracao em `logs/raias/wt-codex-o121-225453.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o121-231540** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.0 h**
  - sem declaracao em `logs/raias/wt-codex-o121-231540.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o121-232242** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.7 h**
  - sem declaracao em `logs/raias/wt-codex-o121-232242.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o121-234346** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.5 h**
  - sem declaracao em `logs/raias/wt-codex-o121-234346.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o121-235356** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.2 h**
  - sem declaracao em `logs/raias/wt-codex-o121-235356.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o317-112213** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **87.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o317-112213.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o317-120341** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 16 arquivo(s) sujo(s), commit a frente ha **87.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o317-120341.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o38-004105** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **50.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o38-004105.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o38-114817** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **39.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o38-114817.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o38-121352** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **39.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o38-121352.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o38-134132** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **37.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o38-134132.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o38-145612** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **36.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o38-145612.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o38-155433** (`(detached)`) -- **SEM AGENTE**
  - 21 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **35.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o38-155433.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o38-180812** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **32.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o38-180812.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o38-195853** (`(detached)`) -- **SEM AGENTE**
  - 30 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o38-195853.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o38-214433** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **53.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o38-214433.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-000638** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-000638.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-010351** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 46 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-010351.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-010352** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 14 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-010352.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-041541** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-041541.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-043716** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-043716.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-045728** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-045728.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-062429** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-062429.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-063715** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-063715.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-173300** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-173300.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-195600** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **55.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-195600.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-220835** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **52.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-220835.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-224842** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **52.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-224842.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-231806** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **52.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-231806.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-232740** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **51.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-232740.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-o50-celula-apos-desligamento-235543** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **51.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-o50-celula-apos-desligamento-235543.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-p14-confirmar-implausivel-sem-motivo-035900** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **47.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-p14-confirmar-implausivel-sem-motivo-035900.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-p14-confirmar-implausivel-sem-motivo-144205** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **36.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-p14-confirmar-implausivel-sem-motivo-144205.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-p14-confirmar-implausivel-sem-motivo-183451** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **32.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-p14-confirmar-implausivel-sem-motivo-183451.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-p14-confirmar-implausivel-sem-motivo-193932** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **55.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-p14-confirmar-implausivel-sem-motivo-193932.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-p14-confirmar-implausivel-sem-motivo-214831** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **53.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-p14-confirmar-implausivel-sem-motivo-214831.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-piramide-dos-juizes-015700** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **49.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-piramide-dos-juizes-015700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-piramide-dos-juizes-083801** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-piramide-dos-juizes-083801.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-piramide-dos-juizes-083802** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-piramide-dos-juizes-083802.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-piramide-dos-juizes-085639** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-piramide-dos-juizes-085639.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-piramide-dos-juizes-090238** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-piramide-dos-juizes-090238.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-piramide-dos-juizes-200627** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **54.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-piramide-dos-juizes-200627.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-003105** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **74.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-003105.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-011437** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **50.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-011437.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-072331** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-072331.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-124801** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **38.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-124801.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-161153** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **59.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-161153.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-192322** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **56.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-192322.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-210502** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **53.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-210502.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-214514** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **53.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-214514.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-215719** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **53.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-215719.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-pista-peso-232022** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **75.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-pista-peso-232022.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-publicador-numa-passada-162452** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **59.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-publicador-numa-passada-162452.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-publicador-numa-passada-180939** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-publicador-numa-passada-180939.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-reabrir-questionario-destrutivo-081200** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **43.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-reabrir-questionario-destrutivo-081200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-reabrir-questionario-destrutivo-092012** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-reabrir-questionario-destrutivo-092012.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-reabrir-questionario-destrutivo-143809** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **36.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-reabrir-questionario-destrutivo-143809.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-reabrir-questionario-destrutivo-144859** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **36.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-reabrir-questionario-destrutivo-144859.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-reabrir-questionario-destrutivo-172200** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **57.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-reabrir-questionario-destrutivo-172200.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-reabrir-questionario-destrutivo-175437** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **33.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-reabrir-questionario-destrutivo-175437.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-reabrir-questionario-destrutivo-204032** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **50.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-reabrir-questionario-destrutivo-204032.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-resolver-f1-102610** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **16.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-resolver-f1-102610.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-retrato-cai-no-link-121805** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **230.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-retrato-cai-no-link-121805.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-rotulo-aplicada-sem-batida-030814** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **48.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-rotulo-aplicada-sem-batida-030814.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-rotulo-aplicada-sem-batida-052042** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **46.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-rotulo-aplicada-sem-batida-052042.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-rotulo-aplicada-sem-batida-174000** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-rotulo-aplicada-sem-batida-174000.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-rotulo-aplicada-sem-batida-211438** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **53.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-rotulo-aplicada-sem-batida-211438.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-053857** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **91.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-053857.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-060712** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-060712.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-202400** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-202400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-selos-lentos-censo-300-224532** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.5 h**
  - sem declaracao em `logs/raias/wt-codex-selos-lentos-censo-300-224532.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vinculo-de-hoje-fora-do-censo-030207** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **48.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vinculo-de-hoje-fora-do-censo-030207.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vinculo-de-hoje-fora-do-censo-061128** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vinculo-de-hoje-fora-do-censo-061128.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vinculo-de-hoje-fora-do-censo-082400** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vinculo-de-hoje-fora-do-censo-082400.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vinculo-de-hoje-fora-do-censo-093437** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vinculo-de-hoje-fora-do-censo-093437.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vinculo-de-hoje-fora-do-censo-114630** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **39.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vinculo-de-hoje-fora-do-censo-114630.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vinculo-de-hoje-fora-do-censo-131017** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **38.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vinculo-de-hoje-fora-do-censo-131017.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vinculo-de-hoje-fora-do-censo-161700** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **58.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vinculo-de-hoje-fora-do-censo-161700.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-codex-vinculo-de-hoje-fora-do-censo-235147** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **51.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-codex-vinculo-de-hoje-fora-do-censo-235147.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-a4-rotulo-pilula-0215** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **49.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-a4-rotulo-pilula-0215.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-in5** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **19.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-in5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-instrumento-in1** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **36.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-instrumento-in1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-instrumento-in2** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-instrumento-in2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-instrumento-in3** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **23.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-instrumento-in3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-rf2-in4** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **23.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-rf2-in4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-selos-entrada-cj1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **45.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-selos-entrada-cj1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comboio-uma-bateria** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **17.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comboio-uma-bateria.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-k1-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-k1-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-k1-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-k1-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-k1-c** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-k1-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-k4-a** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **47.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-k4-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-k4-b** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **47.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-k4-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-k4-c** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **47.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-k4-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-m2-a** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-m2-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-m2-b** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-m2-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-m2-c** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-m2-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-s1-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-s1-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-comp-rec-s1-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-comp-rec-s1-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-competencia-rec-s2-a** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **58.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-competencia-rec-s2-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-competencia-rec-s2-b** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **58.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-competencia-rec-s2-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m11-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **25.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m11-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m11-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **25.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m11-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m11-c** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **25.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m11-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m5-a** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **38.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m5-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m5-b** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **38.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m5-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m5-c** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **38.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m5-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m6-a** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m6-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m6-b** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m6-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m6-c** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m6-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m7c-a** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **35.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m7c-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m7c-b** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **35.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m7c-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m7c-c** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **35.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m7c-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m8-a** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **32.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m8-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m8-b** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **32.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m8-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m8-c** (`(detached)`) -- **SEM AGENTE**
  - 15 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **32.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m8-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m9-a** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **31.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m9-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m9-b** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **31.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m9-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-rec-m9-c** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **31.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-rec-m9-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-cpuj-sonda-m10-210854** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-cpuj-sonda-m10-210854.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-alcance-nova** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **62.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-alcance-nova.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-diff-jgb3-base** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.0 h**
  - sem declaracao em `logs/raias/wt-dia-diff-jgb3-base.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-diff-jgb3-obra** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.1 h**
  - sem declaracao em `logs/raias/wt-dia-diff-jgb3-obra.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-jga6** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.9 h**
  - sem declaracao em `logs/raias/wt-dia-jga6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-jgb3** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.1 h**
  - sem declaracao em `logs/raias/wt-dia-jgb3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-cl1-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **25.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-cl1-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-cl1-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **25.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-cl1-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-cl1-c** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **25.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-cl1-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-cl1c-a** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **24.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-cl1c-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-cl1c-b** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **24.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-cl1c-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-cl1c-c** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **24.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-cl1c-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-cl1d-a** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **19.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-cl1d-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-cl1d-b** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **19.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-cl1d-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-cl1d-c** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **19.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-cl1d-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-dna1-a** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-dna1-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-dna1-b** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-dna1-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-ga-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **19.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-ga-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-ga-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **19.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-ga-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-ga-c** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **19.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-ga-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-ga2-a** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **18.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-ga2-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-ga2-b** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **18.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-ga2-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-ga2-c** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **18.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-ga2-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-ga4** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **5.6 h**
  - sem declaracao em `logs/raias/wt-dia-rec-ga4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-ga5** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.9 h**
  - sem declaracao em `logs/raias/wt-dia-rec-ga5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-gb2** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **5.6 h**
  - sem declaracao em `logs/raias/wt-dia-rec-gb2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-gb3** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **4.7 h**
  - sem declaracao em `logs/raias/wt-dia-rec-gb3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-gd-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **17.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-gd-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-gd-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **17.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-gd-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan1-a** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **55.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan1-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan1-b** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **55.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan1-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan2-a** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **47.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan2-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan2-b** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **47.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan2-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan2-c** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **47.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan2-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan3-a** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan3-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan3-b** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan3-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan3-c** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan3-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan4-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan4-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan4-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan4-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan4-c** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan4-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan5-a** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan5-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan5-b** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **28.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan5-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan5-c** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **28.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan5-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan6-a** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan6-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan6-b** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **28.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan6-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jan6-c** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **28.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-jan6-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jga6** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.9 h**
  - sem declaracao em `logs/raias/wt-dia-rec-jga6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-jgb3** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **2.1 h**
  - sem declaracao em `logs/raias/wt-dia-rec-jgb3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-prop4-a** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **62.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-prop4-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-prop4-b** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **62.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-prop4-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-rec-prop4-c** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **62.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-dia-rec-prop4-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-dia-volta-gb3** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.7 h**
  - sem declaracao em `logs/raias/wt-dia-volta-gb3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-e4c-pouso2-174015** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **561.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-e4c-pouso2-174015.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-o122-0806** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **91.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-o122-0806.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-selos-e4-1123** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 10 arquivo(s) sujo(s), commit a frente ha **88.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-selos-e4-1123.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-ensaio-uisetas-0410** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **91.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-ensaio-uisetas-0410.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-esmeril-juncao-t2** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-esmeril-juncao-t2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-esmeril-juncao-t3** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-esmeril-juncao-t3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft1-M1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft1-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft1-M2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft1-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft1-M3** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft1-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft1-M4** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft1-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft1-M5** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft1-M5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft1-M6** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft1-M6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft1-RED** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 5 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft1-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft1-controle** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **57.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft1-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft2-M1** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft2-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft2-M2** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft2-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft2-M3** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft2-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft2-M4** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft2-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft2-M5** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft2-M5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft2-M6** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft2-M6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft2-M7** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft2-M7.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft2-RED** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 5 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft2-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft2-controle** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **56.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft2-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft3-a** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **53.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft3-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft3-b** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **53.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft3-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft5-a** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft5-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-folgat-rec-ft5-b** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-folgat-rec-ft5-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-alcance-f20d** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-alcance-f20d.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-c72-a-1418** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **85.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-c72-a-1418.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-diff-f19-nova** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **61.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-diff-f19-nova.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-diff-f8-033442** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **73.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-diff-f8-033442.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-diff-teto1-obra** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.3 h**
  - sem declaracao em `logs/raias/wt-intervalo-diff-teto1-obra.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-main-1219** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **86.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-main-1219.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f16b** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **64.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f16b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f18a** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **63.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f18a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f18b** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **63.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f18b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f18c** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **63.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f18c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f18d** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **63.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f18d.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f18e** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **63.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f18e.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f19a** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **61.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f19a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f19b** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **61.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f19b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f20c-a** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f20c-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f20c-b** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f20c-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f20c-c** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **59.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f20c-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f20d-a** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f20d-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f20d-b** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f20d-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f20d-c** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **58.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f20d-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21-a** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **43.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21-b** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **43.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21-c** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **43.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21b-a** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21b-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21b-b** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21b-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21b-c** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21b-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21d-a** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **35.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21d-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21d-b** (`(detached)`) -- **SEM AGENTE**
  - 12 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **35.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21d-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21e-a** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **34.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21e-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-f21e-b** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **34.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-f21e-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-g1** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **15.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-g1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-g2** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **14.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-g2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-rev5** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **6.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-intervalo-rec-rev5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-teto1a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **1.5 h**
  - sem declaracao em `logs/raias/wt-intervalo-rec-teto1a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-teto1b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.5 h**
  - sem declaracao em `logs/raias/wt-intervalo-rec-teto1b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-teto1c** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **1.5 h**
  - sem declaracao em `logs/raias/wt-intervalo-rec-teto1c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-teto1xa** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **1.3 h**
  - sem declaracao em `logs/raias/wt-intervalo-rec-teto1xa.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-teto1xb** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **1.3 h**
  - sem declaracao em `logs/raias/wt-intervalo-rec-teto1xb.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-intervalo-rec-teto1xc** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **1.3 h**
  - sem declaracao em `logs/raias/wt-intervalo-rec-teto1xc.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-juncao-i7base-112217** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **40.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-juncao-i7base-112217.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-limpeza3-s5-selos** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **76.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-limpeza3-s5-selos.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-lote-rec-l1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **18.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-lote-rec-l1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-lote-rec-l2** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **17.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-lote-rec-l2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-lote-rec-l3** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **15.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-lote-rec-l3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-noturno-rec-e5** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **18.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-noturno-rec-e5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-noturno-rec-e5b** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **17.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-noturno-rec-e5b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-noturno-rec-e5c** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **16.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-noturno-rec-e5c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-nv1-M1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-nv1-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-nv1-M2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-nv1-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o121-rec-t3a** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **4.1 h**
  - sem declaracao em `logs/raias/wt-o121-rec-t3a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o121-rec-t3b** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 14 arquivo(s) sujo(s), commit a frente ha **4.1 h**
  - sem declaracao em `logs/raias/wt-o121-rec-t3b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o121-rec-t6a** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **2.6 h**
  - sem declaracao em `logs/raias/wt-o121-rec-t6a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o121-rec-t6b** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **2.6 h**
  - sem declaracao em `logs/raias/wt-o121-rec-t6b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o121-rec-t6c** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **2.6 h**
  - sem declaracao em `logs/raias/wt-o121-rec-t6c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o121-rec-t6d** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **2.6 h**
  - sem declaracao em `logs/raias/wt-o121-rec-t6d.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o121-rec-t7a** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.2 h**
  - sem declaracao em `logs/raias/wt-o121-rec-t7a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o121-rec-t7b** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **3.2 h**
  - sem declaracao em `logs/raias/wt-o121-rec-t7b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o121-red-t1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 9 arquivo(s) sujo(s), commit a frente ha **4.9 h**
  - sem declaracao em `logs/raias/wt-o121-red-t1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-juncao-dz3** (`(detached)`) -- **SEM AGENTE**
  - 16 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **39.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-juncao-dz3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz1-a** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **53.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz1-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz1-b** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **53.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz1-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz10-a** (`(detached)`) -- **SEM AGENTE**
  - 24 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz10-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz10-b** (`(detached)`) -- **SEM AGENTE**
  - 24 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **31.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz10-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz11-a** (`(detached)`) -- **SEM AGENTE**
  - 25 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **30.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz11-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz11-b** (`(detached)`) -- **SEM AGENTE**
  - 25 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **30.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz11-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz12-a** (`(detached)`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz12-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz12-b** (`(detached)`) -- **SEM AGENTE**
  - 26 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **29.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz12-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz13-a** (`(detached)`) -- **SEM AGENTE**
  - 27 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz13-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz13-b** (`(detached)`) -- **SEM AGENTE**
  - 27 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz13-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz14-a** (`(detached)`) -- **SEM AGENTE**
  - 28 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz14-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz14-b** (`(detached)`) -- **SEM AGENTE**
  - 28 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **28.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz14-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz15-a** (`(detached)`) -- **SEM AGENTE**
  - 29 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **27.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz15-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz15-b** (`(detached)`) -- **SEM AGENTE**
  - 29 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **27.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz15-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz16-a** (`(detached)`) -- **SEM AGENTE**
  - 30 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **26.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz16-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz16-b** (`(detached)`) -- **SEM AGENTE**
  - 30 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **26.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz16-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz2-a** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz2-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz2-b** (`(detached)`) -- **SEM AGENTE**
  - 13 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz2-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz3-a** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz3-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz3-b** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz3-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz3-c** (`(detached)`) -- **SEM AGENTE**
  - 18 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz3-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz4-a** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **37.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz4-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz4-b** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **37.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz4-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz4-c** (`(detached)`) -- **SEM AGENTE**
  - 19 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **37.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz4-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz6-a** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz6-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz6-b** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz6-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz6-c** (`(detached)`) -- **SEM AGENTE**
  - 20 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz6-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz8-a** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **33.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz8-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz8-b** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **33.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz8-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz8-c** (`(detached)`) -- **SEM AGENTE**
  - 22 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **33.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz8-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz9-a** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **32.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz9-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o38-rec-dz9-b** (`(detached)`) -- **SEM AGENTE**
  - 23 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **32.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o38-rec-dz9-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-c10-012147** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **50.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-c10-012147.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c10-0** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **50.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c10-0.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c10-1** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c10-1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c10-2** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c10-2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c10-3** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c10-3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c10-4** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c10-4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c10-5** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c10-5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c13-0** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c13-0.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c13-1** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c13-1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c13-2** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c13-2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c13-3** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c13-3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c15-0** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c15-0.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c15-1** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c15-1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c15-2** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c15-2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c15-3** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c15-3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c2-M1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c2-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c2-M2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c2-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c2-M3** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c2-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c2-M4** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c2-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c2-M5** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c2-M5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c2-M6** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c2-M6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c2-RED** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c2-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c2-controle** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c2-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c7-0** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **51.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c7-0.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c7-1** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 9 arquivo(s) sujo(s), commit a frente ha **51.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c7-1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c7-2** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c7-2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c7-3** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c7-3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c7-4** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c7-4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c7-5** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c7-5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c7-6** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **51.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c7-6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c7-7** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **51.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c7-7.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c9-0** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c9-0.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c9-1** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c9-1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c9-2** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 9 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c9-2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c9-3** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c9-3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c9-4** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c9-4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-o50-rec-c9-5** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-o50-rec-c9-5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-hook-stop-9g-v4** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 10 arquivo(s) sujo(s), commit a frente ha **253.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-hook-stop-9g-v4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-opus-selos-lentos-220503** (`opus/selos-lentos-220503`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **210.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-opus-selos-lentos-220503.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or1-M1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or1-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or1-M2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or1-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or1-M3** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or1-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or1-M4** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or1-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or1-M5** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or1-M5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or1-M6** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or1-M6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or1-RED** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **56.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or1-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or1-controle** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **56.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or1-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or2-M2** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or2-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or2-M4** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or2-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or2-M6** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **56.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or2-M6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or2-controle** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **56.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or2-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or3-M7** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **52.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or3-M7.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or3-M9** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **52.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or3-M9.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or3-RED** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **52.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or3-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or3-controle** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **52.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or3-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or3-teto** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **52.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or3-teto.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or5-M11** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or5-M11.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or5-M14** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or5-M14.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or5-M7** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or5-M7.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or5-controle** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or5-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or5-teto** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or5-teto.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or7-M10** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or7-M10.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or7-M18** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or7-M18.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or7-M22** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or7-M22.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or7-controle** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **50.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or7-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or7-teto** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or7-teto.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or8-M19** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or8-M19.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or8-M27** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or8-M27.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or8-M9** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or8-M9.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or8-controle** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **42.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or8-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-orfpar-rec-or8-teto** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-orfpar-rec-or8-teto.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-juncao-mi7a2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-juncao-mi7a2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-juncao-mi7a2b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **28.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-juncao-mi7a2b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-mi3** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **50.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-mi3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-mi4-m2-182520** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **47.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-mi4-m2-182520.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi1-a** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 7 arquivo(s) sujo(s), commit a frente ha **55.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi1-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi1-b** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **55.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi1-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi2-a** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **53.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi2-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi2-b** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **53.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi2-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi4-a** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **47.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi4-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi4-b** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **47.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi4-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi5-a** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi5-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi6-a** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **32.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi6-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi6-b** (`(detached)`) -- **SEM AGENTE**
  - 10 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **32.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi6-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi7-a** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **31.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi7-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-rec-mi7-b** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **31.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-rec-mi7-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-p14-sem-reabrir-mi7** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **31.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-p14-sem-reabrir-mi7.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-par-main-1103** (`(detached)`) -- **SEM AGENTE**
  - 17 commit(s) a frente do `main`, 97 arquivo(s) sujo(s), commit a frente ha **208.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-par-main-1103.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-piramide-jp3** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-piramide-jp3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-piramide-jp4** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **34.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-piramide-jp4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-piramide-rec-jp3-a** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-piramide-rec-jp3-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-piramide-rec-jp3-b** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-piramide-rec-jp3-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-piramide-rec-p3a-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **54.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-piramide-rec-p3a-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-piramide-rec-p3a-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **54.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-piramide-rec-p3a-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq1-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 6 arquivo(s) sujo(s), commit a frente ha **57.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq1-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq1-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq1-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq2-a** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **54.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq2-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq2-b** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **54.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq2-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq3-a** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq3-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq3-b** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **50.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq3-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq4-a** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **43.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq4-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq4-b** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **43.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq4-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq5-a** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **42.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq5-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq5-b** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq5-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq7-a** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **36.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq7-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq7-b** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **36.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq7-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq8-a** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **33.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq8-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-reabrir-rec-rq8-b** (`(detached)`) -- **SEM AGENTE**
  - 8 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **33.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-reabrir-rec-rq8-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-resolver-rec-f2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **16.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-resolver-rec-f2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rev1-juncao-b1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **5.8 h**
  - sem declaracao em `logs/raias/wt-rev1-juncao-b1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i5-M1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i5-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i5-M2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i5-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i5-M3** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i5-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i5-M4** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i5-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i5-M5** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i5-M5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i5-RED** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i5-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i5-controle** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **48.5 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i5-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i6-M1** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i6-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i6-M2** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i6-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i6-M3** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i6-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i6-M4** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i6-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i6-M5** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i6-M5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i6-M6** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i6-M6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i6-M7** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i6-M7.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i6-RED** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i6-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i6-controle** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **45.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i6-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i7-M1** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i7-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i7-M2** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i7-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i7-M3** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i7-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i7-M4** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i7-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i7-RED** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 3 arquivo(s) sujo(s), commit a frente ha **39.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i7-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotrf2-rec-i7-controle** (`(detached)`) -- **SEM AGENTE**
  - 9 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **39.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotrf2-rec-i7-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap1-M1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap1-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap1-M2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap1-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap1-M3** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap1-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap1-M4** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap1-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap1-RED** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap1-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap1-controle** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **57.6 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap1-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap2-1** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **53.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap2-1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap2-2** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **53.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap2-2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap2-3** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **53.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap2-3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap3-1** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap3-1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap3-2** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap3-2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap3-3** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap3-3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-rotulo-rec-ap4-1** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **46.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-rotulo-rec-ap4-1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-c1b-m2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **66.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selos-c1b-m2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-c1b-m3** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **66.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-selos-c1b-m3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-lentos-cb1b** (`(detached)`) -- **SEM AGENTE**
  - 11 commit(s) a frente do `main`, 24 arquivo(s) sujo(s), commit a frente ha **4.5 h**
  - sem declaracao em `logs/raias/wt-selos-lentos-cb1b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-selos-lentos-cb1c** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **3.0 h**
  - sem declaracao em `logs/raias/wt-selos-lentos-cb1c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava-m1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **31.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava-m1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava-m2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **31.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava-m2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava-m3** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **31.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava-m3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava-m4** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **31.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava-m4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-m1** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-m1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-m2** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-m2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-m3** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-m3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-m4** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-m4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-m5** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-m5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-m6** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-m6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-m7** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-m7.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-m8** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-m8.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-m9** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **29.2 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-m9.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-trava2-red** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **31.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-trava2-red.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vigia-disco-131538** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **609.0 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vigia-disco-131538.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr1-M1** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr1-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr1-M2** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr1-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr1-M3** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr1-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr1-M4** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr1-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr1-RED** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **51.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr1-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr1-controle** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **51.4 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr1-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr2-M1** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr2-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr2-M2** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr2-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr2-M3** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr2-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr2-M4** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr2-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr2-M5** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr2-M5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr2-M6** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr2-M6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr2-RED** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **48.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr2-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr2-controle** (`(detached)`) -- **SEM AGENTE**
  - 2 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **48.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr2-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr3-M1** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr3-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr3-M2** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr3-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr3-M3** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr3-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr3-M4** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr3-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr3-M5** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **44.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr3-M5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr3-RED** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 2 arquivo(s) sujo(s), commit a frente ha **44.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr3-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr3-controle** (`(detached)`) -- **SEM AGENTE**
  - 3 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **44.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr3-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M1** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M2a** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M2a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M2b** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M2b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M3a** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M3a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M3b** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M3b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M3c** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M3c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M4** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M5** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M5.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M6** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M6.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M7a** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M7a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-M7b** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-M7b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-RED** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 6 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr4-controle** (`(detached)`) -- **SEM AGENTE**
  - 4 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **42.7 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr4-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr5-M1** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **41.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr5-M1.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr5-M2** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **41.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr5-M2.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr5-M3** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **41.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr5-M3.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr5-M4** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **41.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr5-M4.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr5-RED** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **41.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr5-RED.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr5-controle** (`(detached)`) -- **SEM AGENTE**
  - 5 commit(s) a frente do `main`, 0 arquivo(s) sujo(s), commit a frente ha **41.8 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr5-controle.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr6-a** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr6-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr6-b** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr6-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr6-c** (`(detached)`) -- **SEM AGENTE**
  - 6 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **39.3 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr6-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr7-a** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **38.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr7-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr7-b** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **38.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr7-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-pr7-c** (`(detached)`) -- **SEM AGENTE**
  - 7 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **38.1 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-pr7-c.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-tl1-a** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 4 arquivo(s) sujo(s), commit a frente ha **58.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-tl1-a.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **wt-vinculo-rec-tl1-b** (`(detached)`) -- **SEM AGENTE**
  - 1 commit(s) a frente do `main`, 1 arquivo(s) sujo(s), commit a frente ha **58.9 h** (passou das 6 h da L-105)
  - sem declaracao em `logs/raias/wt-vinculo-rec-tl1-b.agente`: o item 4 do RAIAS-ANDAM-JA cobra linha de motivo no RELATO (lei, `!` ou pista)
- **169 outras worktrees** com arquivo sujo, ZERO commit a frente do `main` e sem declaracao -- copia, nao raia: red_exp_c9_base_122459, wt-a4push-rec-pb1-M1, wt-a4push-rec-pb1-M2, wt-a4push-rec-pb1-M3, wt-a4push-rec-pb1-RED, wt-a4push-rec-pb2-M1, wt-a4push-rec-pb2-M2, wt-a4push-rec-pb2-M3, wt-a4push-rec-pb2-M4, wt-a4push-rec-pb2-RED, wt-abono-ja10-2336, wt-abono-ja10b-cb2, wt-abono-ja11, wt-abono-rec-a10-a, wt-abono-rec-a10-b, wt-abono-rec-a10-c, wt-abono-rec-a11, wt-abono-rec-a8e-a, wt-abono-rec-a8e-b, wt-abono-rec-a8f-a, wt-abono-rec-a8f-b, wt-abono-rec-a8g-a, wt-abono-rec-a8g-b, wt-abono-rec-a9-a, wt-abono-rec-a9-b, wt-abono-rec-a9-c, wt-app-rec-d2-a, wt-app-rec-d2-b, wt-app-rec-d2-c, wt-aviso-rec-g1-a, wt-aviso-rec-g1-b, wt-aviso-rec-g2-b, wt-aviso-rec-g3-a, wt-aviso-rec-g3-b, wt-aviso-rec-g4-a, wt-aviso-rec-g4-b, wt-codex-bo-rotulo-fila-do-laudo-j1-105928, wt-codex-bo-rotulo-terceiro-vocabulario-011857, wt-codex-o317-060257, wt-comboio-selos-entrada-abono-cj5, wt-comboio-selos-entrada-cj2, wt-comboio-selos-entrada-reabrir-abono-cj4, wt-comboio-selos-entrada-reabrir-cj3, wt-desligado-juncao-0955, wt-ensaio-o317-0927, wt-ensaio-petrea-w12-1725, wt-hj066-rec-c1-M1, wt-hj066-rec-c1-M2, wt-hj066-rec-c1-M3, wt-hj066-rec-c1-M4, wt-hj066-rec-c1-RED, wt-intervalo-rec-b1-0, wt-intervalo-rec-b1-1, wt-intervalo-rec-b1-main, wt-intervalo-rec-rev1, wt-intervalo-rec-tr6-0, wt-intervalo-rec-tr6-1, wt-intervalo-rec-tr6c, wt-laudoj1-rec-rd2-a, wt-laudoj1-rec-rd2-b, wt-laudoj1-rec-rd3-a, wt-laudoj1-rec-rd4-a, wt-laudoj1-rec-rd5-a, wt-o38-rec-dz17-b, wt-o50-rec-c16-a, wt-o50-rec-c16-b, wt-o50-rec-c16-c, wt-o50-rec-c17-a, wt-o50-rec-c17-b, wt-o50-rec-c17-c, wt-o50-rec-c18-b, wt-o50-rec-c18-c, wt-o50-rec-c19-a, wt-o50-rec-c19-b, wt-o50-rec-c19-c, wt-o50-rec-c20-b, wt-o50-rec-c20-c, wt-o50-rec-c21-b, wt-o50-rec-c21-c, wt-o50-rec-c21-e, wt-o50-rec-c21-f, wt-orfas-rec-s1-M1, wt-orfas-rec-s1-M2, wt-orfas-rec-s1-M3, wt-orfas-rec-s1-M4, wt-orfas-rec-s1-M5, wt-orfas-rec-s1-RED, wt-p14-rec-mi7a-a, wt-p14-rec-mi7a-b, wt-p14-rec-mi7a2-a, wt-p14-rec-mi7a2-b, wt-p14-rec-mi7b-a, wt-p14-rec-mi7b-b, wt-pilhe-rec-uh1-M1, wt-pilhe-rec-uh1-M2, wt-pilhe-rec-uh1-M3, wt-pilhe-rec-uh1-M4, wt-pilhe-rec-uh1-M5, wt-pilhe-rec-uh1-M6, wt-pilhe-rec-uh1-RED, wt-pista-nvagas-025019, wt-qvivas-rec-j1-a, wt-qvivas-rec-j1-b, wt-qvivas-rec-j2-a, wt-qvivas-rec-j2-b, wt-qvivas-rec-j2-c, wt-qvivas-rec-j3-a, wt-qvivas-rec-j3-b, wt-qvivas-rec-j3-c, wt-rotfil-rec-rf1-M1, wt-rotfil-rec-rf1-M2, wt-rotfil-rec-rf1-M3, wt-rotfil-rec-rf1-M4, wt-rotfil-rec-rf1-M5, wt-rotfil-rec-rf1-M6, wt-rotfil-rec-rf1-RED, wt-rotfil-rec-rf2-1, wt-rotfil-rec-rf2-2, wt-rotfil-rec-rf2-3, wt-rotrc-rec-rc2-M1, wt-rotrc-rec-rc2-M2, wt-rotrc-rec-rc2-M3, wt-rotrc-rec-rc2-RED, wt-rotrc-rec-rc3-M1, wt-rotrc-rec-rc3-M2, wt-rotrc-rec-rc3-M3, wt-rotrc-rec-rc3-M4, wt-rotrc-rec-rc3-RED, wt-rotrf2-rec-i10-a, wt-rotrf2-rec-i10-b, wt-rotrf2-rec-i8-M1, wt-rotrf2-rec-i8-M2, wt-rotrf2-rec-i8-M3, wt-rotrf2-rec-i8-M4, wt-rotrf2-rec-i8-RED, wt-rotrf2-rec-i9-a, wt-rotrf2-rec-i9-b, wt-rotrf2-rec-rf2b-b, wt-trava-red, wt-vinclt-rec-lt1-M1, wt-vinclt-rec-lt1-M2, wt-vinclt-rec-lt1-RED, wt-vinculo-rec-fd1-a, wt-vinculo-rec-fd1-b, wt-vinculo-rec-gv1-a, wt-vinculo-rec-gv1-b, wt-vinculo-rec-gv2-a, wt-vinculo-rec-gv2-b, wt-vinculo-rec-he1-a, wt-vinculo-rec-he1-b, wt-vinculo-rec-lc1-a, wt-vinculo-rec-lc1-b, wt-vinculo-rec-lt2-M1, wt-vinculo-rec-lt2-M2, wt-vinculo-rec-lt2-RED, wt-vinculo-rec-pd1-b, wt-vinculo-rec-pd2-a, wt-vinculo-rec-pd2-b, wt-vinculo-rec-rf1-a, wt-vinculo-rec-rf1-b, wt-vinculo-rec-rf2-a, wt-vinculo-rec-rf2-b, wt-vinculo-rec-rf3-a, wt-vinculo-rec-rf3-b, wt-vinculo-rec-rj1-a, wt-vinculo-rec-rj1-b, wt-vinculo-rec-rj2-a, wt-vinculo-rec-rj2-b, wt-vinculo-red-lt2-main

**sem agente: 609** (raia com commit a frente e sem declaracao, esperado 0) -- **a frente do main ha mais de 6 h: 564** -- uniao medida: 778

> Raia sem agente por mais de um marco pede linha de motivo no RELATO -- lei, `!` ou pista (item 4 do aval).

## Obras interrompidas (L-119)

- **SILENCIO-VENCIDO-VOLTA** -- interrompida por `QUARENTENA-DO-COLAB`, desde **29/10 00:19** (1299.1 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA pouso de QUARENTENA-DO-COLAB; base SILENCIO-VENCIDO-VOLTA@7e8648704 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11
- **QUARENTENA-DO-COLAB** -- interrompida por `OPUS-REPROVOU`, desde **29/10 00:19** (1299.1 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Claude-desenho; DESTRAVA desenho; base wt-quarentena-svv-151703@c9a2a3846 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); reapli
- **PADRAO-DE-CIMA** -- interrompida por `PDC-DESENHO`, desde **31/10 22:01** (1229.4 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Claude-desenho; DESTRAVA desenho; base PADRAO-DE-CIMA@7635c1c8a (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); decisao de desen
- **COBPARC-FILA-RELOGIO** -- interrompida por `ESTACIONADA-POR-AVAL`, desde **02/11 10:49** (1192.6 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA nada; base COBPARC-FILA-RELOGIO@ab828ddcf (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); mutantes_v4 + suite + o
- **BUG-ENC-CELULAS-FORMA** -- interrompida por `F2 em 01/11 16:19 falta: via singular, selos, suite e impacto (vaga devolvida a F2); raia wt-e4carga-155931, ref refs/rescaldo/1211/wt-e4carga-155931 @a2cd7981d, arquivos fora S7 em logs/rescaldo/1211/censo.r (RESCALDO-DAS-RAIAS-1211). fila 1 (bug, fura)`, idade **nao medivel** (a celula nao diz `em DD/MM HH:MM`) -- **VOLTOU**: a obra FECHOU
  - falta: via singular, selos, suite e impacto (vaga devolvida a F2); raia wt-e4carga-155931, ref refs/rescaldo/1211/wt-e4carga-155931 @a2cd7981d, arq
- **V3-RETOMA-PERIODOS-DA-CELULA** -- interrompida por `P5-MOTOR`, desde **31/10 22:03** (1229.4 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Ronald; DESTRAVA lei período não guardado na célula; base V3-RETOMA-PERIODOS-DA-CELULA@c71b1038b (lista unica GRADE-MESTRA, RESCALDO-CO
- **V3-RETOMA-FILA** -- interrompida por `POUSO-DA-V3`, desde **31/10 13:01** (1238.4 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA pouso de V3; base V3-RETOMA-FILA@0448d88f1 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); pouso da V3; raia wt-d
- **CODEX-CONTEXTO-DA-CASA** -- interrompida por `CONSTRUTORES-EM-VOO`, desde **30/10 18:10** (1257.2 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA nada; base CODEX-CONTEXTO-DA-CASA@4435ec647 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); briefs dos construtor
- **O275** -- interrompida por `FORMA-A-X-FORMA-B`, desde **15/10 19:46** (1615.6 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Ronald; DESTRAVA lei FORMA A x FORMA B; base O275@32c8c259e (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); corte entre FORMA A
- **LASTRO-DEGRAU-2** -- interrompida por `CENSO-DE-LEITORES`, desde **29/10 13:02** (1286.4 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA nada; base LASTRO-DEGRAU-2@de6097212 (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); cura anterior no construtor
- **O10-C** -- interrompida por `SOLO-LISTA-DO-ADMIN`, desde **06/11 17:02** (1090.4 h) -- **passou das 24 h da L-119** -- **AINDA FORA DA ORDEM VIVA**
  - falta: DONO Code; DESTRAVA nada; base O10-C@a40577fba (lista unica GRADE-MESTRA, RESCALDO-CORTE-1511 15/11); volta 2 com lista do admin e porta de

**interrompidas_mais_de_24h: 10** (esperado 0) -- abertas: 10 de 11 registradas; topo da ORDEM VIVA: `ORDEM-VIVA-1912-1012`

> Obra interrompida ha mais de 24 h e divida da L-119: ela volta ao topo assim que o interruptor pousa, sem esperar pedido dele.

## Fio morto (O261)

**fio morto: 0** (esperado 0; `fio_morto_alcance`, universo do alcance 2042 dias) -- de **hoje pra frente** 2 -- fora do alarme ate o passivo zerar (fora do `alarma_em_0` do carimbo)

- universo antigo / regressao: `fio_morto` 170 (esperado 0), `fio_morto_cobrando` 170, e de hoje pra frente 1, que nao conta (o teto e do `cartorio.julgar_celula`, nao deste leitor)
- **FORA DO ESPERADO** (carimbo inteiro): `cadastro_sem_turno` mediu 12 e o carimbo espera 0, `ferias_ausencia_sem_agendamento` mediu 59 e o carimbo espera 0, `ferias_concedidos_maior` mediu 1 e o carimbo espera 0, `ferias_dia_sem_ausencia` mediu 5 e o carimbo espera 0, `fio_morto` mediu 170 e o carimbo espera 0, `fio_morto_cobrando` mediu 170 e o carimbo espera 0, `fio_morto_com_alvo` mediu 1 e o carimbo espera 0, `materializada_viva` mediu 65 e o carimbo espera 0, `validada_projetada_sem_linha` mediu 15128 e o carimbo espera 0
- medido em **2026-12-21T07:53:42.110892-03:00** (19.5 h), dia julgado **2026-12-21**, banco `saas_hasner`
- a rodada ALARMOU: `fio_morto`, `fio_morto_cobrando`, `fio_morto_com_alvo`

## Resolver dia recusado hoje

**Resolver dia recusado hoje: 0** (2026-12-22) -- fonte `app/core/recusa_critica.py::resolver_dia_recusado`, linha do `ponto.log`.

**porta do export falhou ou divergiu hoje: 0** (2026-12-22, esperado 0) -- fonte `app/core/recusa_critica.py::porta_export_falhou_hoje`, linha do `ponto.log`.

## Codex (limite)

**codex recusado por limite: 0 nas ultimas 24 h** (total 19, ultima 2026-12-10 04:27:05) -- fonte `logs/codex/limite.log`, escrito por `bin/codex_pergunta.sh` (rc LIMITE = 75; o Code segue pelo sonnet). chamadas ao Codex nas ultimas 24 h por papel: leitura 70, censo 1, verificador 71, sonda 8, construtor 58. ultimas 5 chamadas (hora, obra, papel, rc): 2026-12-22 02:02:55 SELOS-LENTOS-CENSO-300 verificador rc=0; 2026-12-22 02:04:32 SELOS-LENTOS-CENSO-300 verificador rc=0; 2026-12-22 02:08:55 INTERVALO-PRE-ASSINALADO-CONTRATO verificador rc=0; 2026-12-22 03:22:26 PORTA-MEDE-A-QUE-VAI-SAIR verificador rc=em curso; 2026-12-22 03:22:27 O121 construtor rc=em curso. uso semanal do plano `pro`: janela principal 65.0% usado (semanal).

vagas do construtor Codex nas ultimas 24h: **58** abertura(s) (vaga 1: 44, vaga 2: 14); aberta(s) sem fechamento: **1** (trilha sem par, nunca ocupada: quem diz presa e o flock) -- 22/12 03:22 O121 vaga 1

## Orcamento de contexto

contexto: 164032 tokens (gatilho 169372), pct nao sei (modelo sem janela declarada (claude-opus-5-6)) | desde o clear: 0.1h, 0 marcos | CLEAR atendido 97 x seguiu sem clear 15

## Disjuntores (DISJUNTOR-E-CLEAR-RAPIDO)

disparos 24 h (esperado 0): B1=0, B3=3, B4=0, ANEXO-ENXUTO=0 | negacoes 24 h: 62 (sem linha no RELATO, esperado 0: 0) | verificador final sem obra lida (esperado 0): 8 (historico anterior a cura: 6, obras no RELATO) | B3 liberado 24 h: desenho=2, erro-bobo=0 | contexto principal no ultimo Stop: 164032 tokens (Stop 03:23) | espera PAREI ! CLEAR -> /clear: 2.4 min em 22 | recados CLEAR sem operador 24 h: 18 | cache lido 2026-12-22: 81M tokens (ref 30/10 = 390M) | cota 7d: 5% | pisos: pos-compact 138745 (2026-12-22 03:17:47), pos-clear 65057 (2026-12-22 01:19:44) | gatilho C1: 169372 (piso pos-compact 138745 (2026-12-22 03:17:47), teto 200000) | Codex tokens por chamada hoje: construtor 3 chamadas, soma 42.5M, media 14.15M, leitura 6 chamadas, soma 28.5M, media 4.76M, verificador 11 chamadas, soma 17.6M, media 1.60M | Codex orcamento: usado hoje 3.0 pp x orcamento 7.9 pp/dia (semana 65%, dentro) | placar MAIS-CODEX (5): ao Codex 24 h (inicios no wrapper, inclui rc 3/4): leitura 70, censo 1, verificador 71, sonda 8, construtor 58, outro 0 | agentes Claude 24 h por modelo/tipo: opus/verificador 34 (motivo de cada desvio: nao lido -- incompleto) | tentativas de construtor sem censo aprovado nas 24 h (esperado 0; tentativa = `ini` construtor do chamadas.log, iniciada no wrapper, nao prova que o Codex rodou; sem CENSO APROVADO do wrapper da mesma obra+pid+hash ate 600 s antes; + Agent que passou o hook com a chave desligada): 0 | tentativas de construtor com censo aprovado nas 24 h (ini casado + Agent APROVADO): 58 | aprovacoes do censo nas 24 h (linhas CENSO APROVADO da trilha; uma linha cobre todos os briefs da abertura; nao e abertura): 171 | aberturas negadas por censo nas 24 h: 16 | horas entre a 1a negativa por censo de uma obra e a aprovacao seguinte do brief dela (uniao dos intervalos NEGOU -> APROVADO, 24 h): 24.0 h (esperando agora: CLAUDE-MD-ENXUTO-3, COLHEITA-NUM-BASH, TELA-DIZ-O-QUE-O-SERVIDOR-DISSE, TIPO-NA-FONTE)

## Leitores com derivacao propria do dia (PROGRAMA-CELULA-E-O-DIA)

**leitores com derivacao propria do dia: 0** (status 0 + valor 0) -- esperado no FIM do programa: **0**; catraca declarada: 0 (so encolhe). Medido no ato por AST em 804 arquivos de producao.

_Medidor `app/core/medida_leitor_do_dia.py`; catraca `core/tests/test_medida_leitor_do_dia.py`. O metodo NAO ve: status por INDIRECAO sem literal na funcao (s = MAPA[x], s = f(x)) -- a tabela/funcao chamada e que tem de cair; derivacao que nao vira palavra (booleanos turno_aberto/futuro, relogio lido no leitor) -- so aparece quando vira palavra; funcao que produz UMA palavra so (default do tipo else 'sem_dados'); template e JS (.html/.js nao entram); vocabulario inventado depois deste instrumento, enquanto nao declarado em VOCABULARIO_PARALELO; VALOR mede so os LEITORES da S3 (lista fechada, heranca do criterio (b)): arquivo novo fora dela nao entra; o detector de VALOR (criterio (b) da S3, inalterado) nao atravessa BoolOp: (getattr(p, 'minutos_x', 0) or 0) / 60 passa (hoje so no MONTADOR, ponto/services/espelho.py:113-114); decisao nova num leitor declarado que REUSA o mesmo numero de literais (troca uma palavra por outra) nao sobe sitios._

## Pareadores e derivacoes de dia fora dos juizes (MOTOR-LE-O-TURNO)

**pareadores fora do juiz do par: 9** -- esperado no FIM: **0**.

| funcao | criterio | linhas |
|---|---|---|
| `escala/utils.py::_alinhar_por_papel` | A1 | 542 |
| `escala/utils.py::_papeis_por_alternancia` | A1 | 509 |
| `ponto/calculador/nucleo.py::minutos_do_oraculo` | A1 | 250 |
| `ponto/management/commands/e6_piso_autopsia.py::Command.handle` | A1 | 101 |
| `ponto/management/commands/vigiar_motor_autoridade.py::Command.handle` | A1 | 85 |
| `ponto/turnos.py::_pares_marcados` | A1 | 795 |
| `ponto/motor_calculo_v2.py::turnos_via_autoridade` | nomeado (porta_parear_turnos) | 556 |
| `ponto/motor_calculo_v2.py::MotorBase._turnos_do_juiz` | nomeado (porta_turnos_de_batidas) | 986 |
| `ponto/motor_calculo_v2.py::MotorBase.calcular_mes` | nomeado (heranca_por_gap) | 2756 |

**derivacoes de dia fora do juiz do turno: 47** -- esperado no FIM: **0**.

| funcao | criterio | linhas |
|---|---|---|
| `chamados/management/commands/migrar_data_evento_dia_do_turno.py::_fonte_viva` | B1 | 103 |
| `chamados/management/commands/migrar_data_evento_dia_do_turno.py::classificar` | B1 | 159 |
| `chamados/services/disputa_emissao.py::_orfao_resolvido_cross_meianoite` | B1 | 810,811 |
| `chamados/services/materializacao.py::_dia_do_plantio` | B1 | 640 |
| `chamados/services/materializacao.py::_plantio_preenche_furo_na_data` | B1 | 458 |
| `chamados/services/materializacao.py::_recusa_ancora_do_slot` | B1 | 657 |
| `chamados/services/passivo_validado.py::reparar` | B1 | 386 |
| `core/esteira_vigia.py::instante_de_ontem` | B1 | 1108 |
| `escala/management/commands/hub_smoke.py::Command.handle.win_map` | B1 | 95 |
| `escala/utils.py::montar_grade_prevista` | B1 | 843 |
| `escala/utils.py::montar_grade_prevista_periodo_por_turno` | B1 | 1599,1664,1677,1685,1969 |
| `folha/export.py::dias_ferias_com_batida` | B1 | 518 |
| `ponto/calculador/nucleo.py::minutos_do_oraculo` | B1 | 117,141,239 |
| `ponto/janelas.py::competencia_fechada` | B1 | 96 |
| `ponto/management/commands/desvio_o68b.py::Command._autopsia` | B1 | 112,121,136 |
| `ponto/management/commands/detectar_intervalo_ausente.py::furos_intervalo` | B1 | 83 |
| `ponto/management/commands/detectar_par_relampago.py::varrer_pares_embutidos` | B1 | 181 |
| `ponto/management/commands/plano_b_no_dinheiro.py::Command.handle._espiao._cm_espiao` | B1 | 88 |
| `ponto/management/commands/reconciliar_fantasmas.py::_parse_pendentes` | B1 | 63 |
| `ponto/management/commands/recusar_ponta_pequena.py::Command.handle` | B1 | 71 |
| `ponto/management/commands/vigia_plantio_overnight.py::batidas_fora_do_turno_da_pergunta` | B1 | 86 |
| `ponto/motor_calculo_v2.py::MotorBase._dia_do_turno_do_par` | B1 | 1055 |
| `ponto/motor_calculo_v2.py::MotorBase._intervalo_descontado_no_dia` | B1 | 1486 |
| `ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade` | B1 | 2371,2411,2436,2516,2518,2528 |
| `ponto/motor_calculo_v2.py::MotorBase._previsto_do_dia` | B1 | 1400 |
| `ponto/motor_calculo_v2.py::MotorBase.calcular_mes` | B1 | 2728,2736,2737 |
| `ponto/motor_calculo_v2.py::_periodos_pelo_marco` | B1 | 631,739,740 |
| `ponto/motor_calculo_v2.py::minutos_noturnos` | B1 | 97,98 |
| `ponto/motor_calculo_v2.py::turnos_via_autoridade` | B1 | 523 |
| `ponto/propositor.py::dia_posicional_completo` | B1 | 364 |
| `ponto/registro_batida.py::_casa_marco_proprio` | B1 | 73 |
| `ponto/services/cartorio.py::_julgar_colab_corpo` | B1 | 1437,1611 |
| `ponto/services/credito_parcial.py::dia_do_periodo` | B1 | 77 |
| `ponto/services/dia_pago.py::_dia_de` | B1 | 132 |
| `ponto/services/espelho.py::autoridade_do_periodo` | B1 | 1088,1088,1107,1107 |
| `ponto/services/fechamento.py::_so_a_data` | B1 | 1946,1946 |
| `ponto/services/fechamento.py::apurar_por_fatia` | B1 | 253,255 |
| `ponto/services/fechamento.py::recalcular_fechamento_mes` | B1 | 892,892,894,894,900,900,920,920 |
| `ponto/services/triagem_batida.py::ramo_regularizar_saida` | B1 | 246,253 |
| `ponto/turnos.py::dia_do_turno_da_batida` | B1 | 3087 |
| `ponto/turnos.py::julgar_evento_da_batida` | B1 | 3268 |
| `relatorios/management/commands/diff_extrato_parcial.py::Command._antes` | B1 | 45,51,58,58,61,67,68 |
| `relatorios/management/commands/diff_extrato_parcial.py::Command.handle` | B1 | 102,102,106,106,140,140 |
| `relatorios/views.py::extrato_parcial` | B1 | 558,558,650 |
| `ponto/motor_calculo_v2.py::turnos_via_autoridade` | nomeado (porta_parear_turnos) | 556 |
| `ponto/motor_calculo_v2.py::MotorBase._turnos_do_juiz` | nomeado (porta_turnos_de_batidas) | 986 |
| `ponto/motor_calculo_v2.py::MotorBase.calcular_mes` | nomeado (heranca_por_gap) | 2756 |

Medido no ato por AST em 804 arquivos de producao.
- a classificar pela regra (fora da catraca) A2_menos_A1: 9 -- `escala/utils.py::montar_grade_prevista_periodo_por_turno`, `ponto/adaptador_motor.py::periodos_de_turnos`, `ponto/calculador/alimentacao.py::pontualidade_por_dia`, `ponto/calculador/alimentacao.py::segmentos_do_motor`, `ponto/calculador/periodo.py::segmentos_do_par`, `ponto/motor_calculo_v2.py::MotorBase._intervalos_na_janela`, `ponto/motor_calculo_v2.py::MotorBase.calcular_mes`, `ponto/motor_calculo_v2.py::_periodos_pelo_marco`, `ponto/motor_calculo_v2.py::minutos_noturnos_dos_intervalos`
- a classificar pela regra (fora da catraca) B2_menos_B1: 121 -- `api/views.py::_espelho_do_mes`, `api/views.py::api_escala_v2`, `api/views.py::api_justificativas`, `api/views.py::api_me`, `api/views_core.py::api_me`, `chamados/detector_anomalias.py::detectar_batida_fora_escala`, `chamados/management/commands/arquivar_competencia_encerrada.py::Command._relatorio`, `chamados/management/commands/arquivar_competencia_encerrada.py::Command.handle`, `chamados/management/commands/arquivar_sem_dia_irrecuperavel.py::Command.handle`, `chamados/management/commands/auditar_invariantes_chamados.py::universo_i6`, `chamados/management/commands/backfill_fio_morto_e4b.py::Command.handle`, `chamados/management/commands/disparar_perguntas_competencia.py::Command.handle`, `chamados/management/commands/materializar_passivo_validado.py::Command.handle`, `chamados/management/commands/medir_passivo_slot_celula.py::Command._medir_ids`, `chamados/management/commands/medir_ramo_slot_celula.py::Command.handle`, `chamados/management/commands/migrar_data_evento_dia_do_turno.py::_saida_esperada_do_turno`, `chamados/management/commands/reparar_passivo_desligamento.py::Command.handle`, `chamados/management/commands/vigiar_fio_morto.py::Command.handle`, `chamados/reconciliador.py::veredito_orfa`, `chamados/services/acoes_chamado.py::acao_aprovar_excecao`, `chamados/services/celula_carimbada.py::por_modulo`, `chamados/services/fabrica_da_celula.py::pauta_cadastro_existente`, `chamados/services/fabrica_da_celula.py::perguntar_pela_celula`, `chamados/services/fabrica_da_celula.py::perguntar_por_eventos`, `chamados/services/fio.py::batida_sem_origem_no_horizonte`, `chamados/services/materializacao.py::_achar_batida_origem`, `chamados/services/pergunta_no_app.py::encerradas_pelo_resolver`, `chamados/services/tarefa_do_dia.py::instancias_do_turno`, `chamados/services/verbos.py::coletar_lente`, `chamados/services/verbos.py::placar_aceite`, `chamados/services/verbos.py::placar_aceite._jan_pos_cobranca`, `chamados/services/vigia_fio.py::censo`, `chamados/veredito_lavrado.py::_hoje`, `chamados/veredito_lavrado.py::relogio_virou`, `colaboradores/management/commands/marcar_feriado_do_posto.py::Command.handle`, `colaboradores/models.py::LinhaTransporte.custo_mensal`, `colaboradores/services/calendario.py::contexto_calendario`, `colaboradores/services/calendario.py::resolver_dia_oferecido_nas_datas`, `colaboradores/services/drawer.py::contexto_drawer`, `colaboradores/services/ficha.py::ficha_do_colab`

_Medidor `app/core/medida_turno_do_par.py`; catraca `core/tests/test_medida_turno_do_par.py`. O metodo NAO ve: Sem tipos/execucao: nomes e atributos podem ser homonimos; nao distingue exibicao, competencia, prazo, pausa e par laboral. Fluxo intrafuncao insensivel a ordem, ramos, sobrescritas e alcance. Nao prova origem interprocedural de argumentos nem se pares vieram do juiz. Chamadas dinamicas, getattr de string (mesmo literal como chamada), getattr calculado e apelidos de import fora do modulo podem escapar. Strings literais de getattr/get/subscrito so propagam marcas lexicais E/S/T. Composicao: so fechamento de chamadas estaticas resolvidas por nome/import; self, metodos de objetos e chamadas por parametros nao sao resolvidos. Destino transitivo nao resolvido/sem registro e ignorado; nao distingue dependencia local ausente de chamada externa. Nao ve HTML/JS, codigo gerado, codigo em strings, corpo de modulo ou lambda; nao percorre pastas excluidas, ocultas nem arquivos test_*.py. A1 so ve range com terceiro argumento literal 2 e zip com duas fatias de passo literal 2. Outros pareadores por estado escapam, salvo portas nomeadas. B1 so ve date() sem argumentos e localdate/data_local com operando marcado lexicalmente; outras regras de meia-noite e herancas escapam, salvo gap nomeado. A2 e B2 sao aproximacoes para classificar, nao prova de derivacao da jornada. A catraca de ocorrencias conta cada no de AST reconhecido por (funcao, padrao). Ocorrencia nova em funcao ja contada sobe a contagem do par. As linhas sao publicadas para auditoria. Portas nomeadas reconhecem chamadas estaticas; gap nomeado reconhece data_jornada = _prev_dj sob if com comparacao de _gap_h. Reescritas dessa forma exigem rever o detector; alias DENTRO do if levanta LookupError nas atribuicoes selecionadas: Assign/AnnAssign/AugAssign/NamedExpr. Fontes Name/Attribute _prev_dj propagam aliases locais ate ponto fixo, sem ordem/ramos/sobrescritas; desempacotamento sem casamento posicional e conservador. O detector nao ve for-target, with-as, setattr, chave de dict literal, Subscript de chave nao constante nem escritor em funcao aninhada. A perda da parcela gap por essas formas e cobrada pela catraca numerica e pela igualdade com CONTAGENS_REGISTRADAS. Renomear a funcao ancora e erro explicito._

## `git log --oneline -5`

```
dda8a96ff RELATO: cinco dias da comp 12 com a saida de depois da meia-noite no dia seguinte, a conferir no DIFF da DIA
69f1f26b4 RELATO: bateria do cb1 verde, 143 selos numa rodada sem queda; opus final aberto
0c177baae RELATO: recorte t8 da O121 verde, 72 mutantes mortos; t9 espera a bateria do cb1
471c1104f RELATO: recorte da cura do teto verde, 25 mutantes mortos; volta inteira em marcha
1b58d511d BACKLOG: abertura do tempo 3 segue o corte da queda por tempo do cb1
```

## `git status --short`

```
 M .claude/settings.json
 M app/config/crons_duracao.json
 M app/docs/HANDOFF-SESSAO.md
?? MOTOR-LE-O-TURNO.lock
?? app/docs/cct/
?? docs/RELATO.md
?? esteira.pausada
?? fatias_agendadas/abono-no-ar/esteira.out
?? fatias_agendadas/abono-no-ar/esteira_agendada.out
?? fatias_agendadas/abono-no-ar/fatia.done
?? fatias_agendadas/abono-no-ar/msg_commit.txt
?? fatias_agendadas/b2-no-ar/
?? fatias_agendadas/fechador-no-ar/
?? fatias_agendadas/o135-teto20/esteira.out
?? fatias_agendadas/o135-teto20/msg_commit.txt
?? fatias_agendadas/o221-pouso3/
?? fatias_agendadas/o221-pouso4/
?? fatias_agendadas/o221-pouso5/
?? fatias_agendadas/o223-pousob_msg.txt
?? fatias_agendadas/o44-deploy/
?? lance
?? pn
?? po
?? scratchpad/
?? sombra.lock
```

## PLACAR-ESTRUTURAL (L-099) -- o placar PRINCIPAL

> O estrutural se separa do dado. Escala errada e batida furada sempre vao existir. O sistema tem de ser 100% coerente, deterministico e idempotente com o cadastro que TEM: se aparece errado no espelho, esta errado em todo lugar do sistema; se aparece certo, esta certo em todo lugar.

**placar_estrutural: 3 fechado(s), 4 parcial(is), 0 pendente(s) de 7 · AMARELO (termometro vencido (7 dias ou mais sem medir): R1)**

| | resultado | numero de hoje | meta | prova |
|---|---|---|---|---|
| **BATERIA** | o CERTIFICADO (L-114): codigo de calculo so esta PRONTO quando passa a BATERIA de cenarios pela REGRA, em banco de teste, pelas escalas canonicas (6x1, 12x36 diurno e noturno, personalizado sem intervalo) -- e cada dia de dono ESTRUTURA que o termometro acha vira CENARIO aqui ou linha na lista do admin, nunca fica sem destino | UMA familia tem bateria declarada -- turno/marcos (lavratura + residuo do intervalo) --, REMEDIDA 09/10 23:1x nos DOIS modulos que a `fonte` nomeia: **16 cenarios / 64 testes**. ESTA LINHA DIZIA 15 E 48, E ENVELHECEU EM HORAS, pela mao de quem a escreveu: o 13o cenario do test_bateria_lavratura.py -- `SaidaPosicionalDepoisDaPausaTest`, 16 testes -- nasceu nos commits de 09/10 (`185b9af0` R1 balde P e `5d9ec893` L-115 pouso 1, no ar as 22:1x) e a contagem ficou atras dele. O metodo de remedicao se autoriza REPRODUZINDO o numero antigo: os 12 cenarios nominais abaixo somam 34 testes exatos, e o segundo modulo da 3/14 exatos; o delta inteiro e o cenario novo. `_BaseLavratura` e `_BaseMarcos` nao sao caso (zero `def test_`). ponto/tests/test_bateria_lavratura.py da 13 cenarios / 50 testes (lampada invertida, match x janela, evento x ata certa, ancora do sweep, cruza meia-noite, orfa nas duas pontas, dia sem celula, isento, ausencia sobre folga, tres pares no mesmo dia, celula regenerada, veredito converge em duas passadas) e ponto/tests/test_r1_pausa_de_autoridade_mista.py da 3 cenarios / 14 testes, estes NASCIDOS DO TERMOMETRO: os 4 dias que o censo de impacto nomeou (col438 11/09, col518 05/09, col334 25/08, col107 06/09), cada um com cadastro, batidas, ata e a resposta da REGRA escritos como CASO antes do codigo (L-110), mais o contra-exemplo adversarial e o MINUTO do dia ao lado da geometria do par. As outras **6 de 7** familias NAO tem bateria declarada, e e por isso que isto e PARCIAL e nao FECHADO | BATERIA pela regra (L-114) VERDE, sem allowlist, nas 4 familias que mexem em dinheiro -- turno/marcos, escala, ausencia/ferias, folha/export (batida, celula/precedencia e chamado ficam FORA do parametro) --, 4o parametro do fim do estrutural ao lado de 20/20, ESPELHO-VERDADE e FOLHA-ONLINE (corte BATERIA-4O-PARAMETRO-2611); 0 dia de dono ESTRUTURA novo sem destino | logs/r1/suite_veredito_20261009.txt (os tres vereditos lidos pelo PAR exigido na secao 3 do CLAUDE.md -- `^(OK|FAILED)( |$)` MAIS `^Ran N tests`: Ran 14 / OK no modulo, Ran 3163 / OK (skipped=7) na familia ponto inteira, Ran 7018 / OK (skipped=35) nos vizinhos; a nota no pe do arquivo mostra a linha de PROSA de log que casaria o padrao sozinha) + logs/r1/achado_papel_x.md (os dois defeitos MEDIDOS que a bateria passou a morder, com o selo do comportamento velho INVERTIDO em vez de apagado) + logs/r1/predicao_censo_v2.txt (a predicao escrita ANTES de rodar, cujo PROIBIDO recusa ela mesma como certificacao) |
| **SOMA** | INVARIANTE, nao termometro (correcao 1 de 09/10 09:1x): as PARTES somam o TOTAL -- os tres donos (ESTRUTURA, CADASTRO, BATIDA) fecham o total de divergentes, e isso vale para qualquer dado, limpo ou sujo | fecha nas duas competencias (medicao de 24/11, a MESMA do R1): 10 -> ESTRUTURA 26 + CADASTRO 75 + BATIDA 217 = 318 divergentes; 11 -> 37 + 79 + 275 = 391. O comando imprime a soma dos donos ao lado da soma das classes (e6_oraculo.py, linha SOMA: 318 = classes 318 e 391 = classes 391) e o CSV do MESMO julgamento da o mesmo total por dono (CSV_POR_DONO 318 e 391). As horas por dono estao na tabela do R1; a igualdade de HORAS e de uniao de colabs parte a parte NAO foi conferida nesta medicao (execucao unica, sem a sonda de partes da de 06/11). E a MESMA medicao do R1 respondendo OUTRA pergunta: o R1 pergunta quanto o espelho diverge do oraculo (VALOR, e por isso desceu para TERMOMETRO); esta linha pergunta se as partes somam (INVARIANTE, e por isso fica aqui com meta ZERO) | ZERO discrepancia entre a soma dos donos e o total, medida em PRODUCAO | logs/r1remede/r1_dono_10_e_11_20261124.txt (linhas AUTORIDADE SOMA e CSV_POR_DONO das duas competencias) |
| **R2** | so ESTRUTURA fica na fila 1; CADASTRO e BATIDA vao para a lista do admin pela MESMA fonte do Cadastro x Realidade, e nao se curam por codigo | gap real = 7 colabs (5 de CADASTRO fora da lista + col392 e col529 sem chamado), nao 82: BATIDA JA tem casa -- 103 de 118 na 09 e 67 de 75 na 10 com chamado carimbado NO DIA. Uma leitura do corte continua na mesa dele (a lista cresce uma secao de batida, ou BATIDA fica no chamado) | 0 colaborador de dono CADASTRO ou BATIDA sem destino | logs/e6_cauda2c/r2_lista_do_admin.py + r2b.py, medidos em prod so leitura |
| **R3** | dia de turno ABERTO aparece EM ABERTO dizendo O QUE FALTA e MANTEM o numero rotulado (a soma dos pares fechados), igual em tela, PDF, cartao, app e TXT; o turno EM CURSO de hoje nao recebe a palavra -- quem esta dentro da jornada nao deixou nada em aberto | A PALAVRA ALCANCOU O TURNO ABERTO e os 5 leitores seguem CONCORDANDO (tela x PDF, cartao x TXT, calendario x espelho: todos 0 nas duas competencias; TXT=0 e RETIDOS=0 nos 6 pares empresa x competencia, medido CRUZADO HEAD x curada na mesma sombra). O VEREDITO, no universo `Colaborador.objects.filter(situacao="ativo")` (533 colabs): **0 dia de turno aberto MUDO** nas duas competencias. 09/2026: 244 dia-colab de turno aberto = 238 com a palavra + 6 DECIDIDOS pela folha (palavra propria) + 0 em curso. 10/2026: 193 = 135 com a palavra + 0 decididos + 58 EM CURSO (corte parte 2). O MUDOS=0 NAO MUDA DE UNIVERSO: no universo `FechamentoMensal` (607 e 572 colabs) da 275 = 269 + 6 + 0 na 09 e 194 = 136 + 0 + 58 na 10 -- e o 6 DECIDIDO e o mesmo nos dois. O `em curso` anda com o relogio POR DESENHO (`turno_aberto_de(agora=None)` le `timezone.now()`, ponto/turnos.py:1401): 3 medicoes no mesmo banco e no mesmo universo (ativos) deram 59 as 09:31, 58 as 09:43 e 51 as 09:55 -- e sao turnos abertos NO INSTANTE DO DUMP (ultima batida da sombra 03/10 04:11), nao gente na jornada agora. Encolher em_curso so empurra dia para a classe COM palavra, nunca para MUDO; o que nao anda e o MUDOS=0. `dias_em_aberto` subiu de 296 para 323 na 09 e de 133 para 145 na 10 -- +27 e +12 dias que ganharam a palavra, 0 que a perderam. SEGUE PARCIAL, e a parte que falta tem nome: a O130 -- a palavra dizer QUAL marco falta (hoje e a string fixa `Em aberto`). A O130 POUSOU E ESTA NO AR: construida e medida em 04/10 05:2x na raia `raia-o130` (`97079d6e` e `4c8a50aa`, os 23 modulos vizinhos em `Ran 184 / OK`), entrou no main pelo merge `381af46b` e o compositor esta no disco que as tres cascas leem -- o ultimo deploy a publica-lo e o de `b5700cbb` em 09/10 22:1x (`logs/l115/o206_deploy.out`). ESTA LINHA AFIRMOU O CONTRARIO POR CINCO DIAS: ela nomeava o `!` da `janela_auth` como a trava, e a trava nao prendia mais nada. Quem desmente nao e a prosa, e o git -- e desde 09/10 quem pergunta e o selo de host `bin/tests/test_placar_nao_afirma_fora_do_ar.sh`, que cruza todo hash citado aqui com `merge-base --is-ancestor`. O numero dela, medido na sombra com as funcoes REAIS (09, emp 2/3/4, 863 colabs, 16.161 dia-colab com celula): a frase fala em 2.405 e cala em 13.756, min 11 / mediana 45 / MAX 88, por UM compositor (`ponto/services/dia_decidido.py::frase_do_que_falta`) que os CINCO leitores leem -- antes dela o `templates/ponto/espelho.html` montava a SEGUNDA redacao sozinho, com o CODIGO cru do marco (`S 19:00`), que o PDF e o celular nao tinham. Juiz novo = 0: os marcos vem da GRADE e a palavra de `Batida.TIPO_CHOICES`. MESMO ASSIM O R3 NAO VIRA FECHADO AQUI -- a clausula `com o que falta` e redacao dele, e placar nao carimba a propria meta. As duas partes do corte de 05:3x estao cumpridas e o MUDOS=0 esta medido nos dois universos; o que nao esta e a clausula `com o que falta`, que e da redacao dele e nao sai daqui para carimbar fechado. A 2a PALAVRA POUSOU em `7765ceb2` (03/10 14:2x, lei dele das 12:4x): o dia com minuto na ata e ZERO par pareavel leva `sem turno pareado` com o numero da ata rotulado, no molde do `Em aberto` -- **48 dia-colab, 312,9 h** na frota 09+10 (eu havia publicado 10 e 34,6 h, que era a premissa, nao a medicao), com **cartao, tela e api em 48 de 48** e a **grade em 25 de 48**, porque `turnos_do_colab` responde diferente conforme a JANELA pedida (col736: 9 turnos em 21/08-20/09 contra 26 em 01/09-30/09) -- e essa discordancia de janela e do O65, nao da palavra | os 5 leitores iguais, ZERO dia de turno aberto MUDO -- nenhum dia contado sem palavra nenhuma -- e a palavra NOMEANDO o marco ausente. NAO e "todo turno aberto ganha a palavra": dia que a folha DECIDIU tem palavra propria, mais informativa (corte R3 parte 1, 03/10 05:3x; LEI-AKITA 4) | logs/r3_cross/ -- r3_frota_invariante.txt (o MUDOS=0, com a sonda r3_frota.py ao lado), r3_cross_09_e_10.txt (TXT=0/RETIDOS=0 cruzado + o caso col643), r3_recon_universo_fechamento.txt (o mesmo invariante no outro universo), r3_detalhe_as_duas_classes.txt (os 6 decididos NOMEADOS com a palavra de cada um, e a prova de que o em-curso e do dump), r3_curso_agregado_classe_inteira.txt (os 51 em curso medidos SEM AMOSTRA: data_turno 02/10 nos 51, maior batida 04:11 = o dump), r3_suite_vizinhos.txt. Antes: logs/e6_cauda2c/r4_pares.txt + r1_dono_09_e_10.txt (dia_batida_impar). A PALAVRA: autoridade em relatorios/cartao_pela_celula.py:273::folha_manda (datas_em_aberto), aplicada em ponto/services/espelho.py:308, em relatorios/pdf_espelho.py:563 (+ badge :708), lida pelo app em api/views.py:1391 e mantida FORA do TXT com linha propria em folha/porta_export.py:466 |
| **R4** | uma resposta so, frota, 09 e 10: tela x PDF, cartao x TXT, espelho x DiaPago, fechamento x soma do DiaPago, topo do cartao x soma das linhas, app x tela, e o 7o par: soma das LINHAS do DiaPago x BADGE da tela (BUG-LINHA-X-BADGE) | CINCO pares em ZERO nas DUAS competencias (tela x PDF, cartao x TXT, fechamento x soma do DiaPago, topo x soma das linhas, e calendario x espelho de brinde); o par 6 e ZERO por CONSTRUCAO (selo de AST). O SEXTO, espelho x DiaPago, REMEDIDO em 11/10 02:2x pela funcao do CONTADOR (folha/porta_export.py::medir, uma chamada por empresa ativa, na sombra): **7 na 09** e **0 na 10**. Este campo dizia "1 na 09" e "6 na 10", e as duas pontas se trocam por razoes DIFERENTES. A CAUSA DAS DUAS PONTAS ESTA MEDIDA desde 11/10 03:5x, e NAO e nenhuma das duas hipoteses que este campo nomeava (espelho moveu / universo moveu por codigo): as duas sao FALSAS, e o que mudou O SETIMO PAR nasceu em 13/10 (BUG-LINHA-X-BADGE): a soma das linhas do DiaPago contra o BADGE da tela, por par (noturnas, atraso, trabalhadas+folga SOMADA), medida pela funcao do CONTADOR (folha/porta_export.py::linha_x_badge, chamada por medir) na SOMBRA, 3 empresas x 2 competencias: **ZERO divergentes** nas seis. A 09 leva **72** em linha_x_badge_na_exportada (emp2 64 / emp3 7 / emp4 1) -- competencia PAGA, dona a O269, apply so apos 14/10 18h --, e a 10 da ZERO, que e a parte A (45cf0353) de pe. PROVA: logs/parteB_sombra.out. e DADO. PERNA 1, o gravado NAO se moveu -- os 7 DiaPago estao lavrados em 30/09 16:56-16:58 e, na frota, **0 das 11.475** linhas de DiaPago da 09 foi re-lavrada depois de 03/10 (L-092 cumprida). PERNA 2, o espelho NAO se moveu -- a funcao REAL `dias_fora_do_dia_pago`, os mesmos 4 colabs, a MESMA sombra, em **TRES arvores** (ca2d50d9 de 03/10, 1f3d616f de 08/10 e o HEAD a96169b5) devolve **7** nas tres, com os MESMOS dias e os MESMOS valores; e o contador tem UM commit em toda a historia (0a918855, 29/09), anterior a propria medicao baseline. PERNA 3, o codigo do universo NAO move o universo -- `classificar_export`, perguntado nas DUAS arvores contra a MESMA sombra, responde IDENTICO (221 na 09 = 1+149+59+12, e 19 na 10), e a UNICA diferenca em todo o censo e o MOTIVO de col882 na 10. E ISSO CORRIGE O QUE ESTE CAMPO DIZIA: col882 **nao** saiu do universo na cura de 04/10 -- na arvore VELHA ele ja esta `fora`, por `furo_espelho`; 98924ef0 so deu nome proprio a porta (`cadastro_zero`), o que e exatamente o que aquele commit mediu no proprio corpo ("UMA linha move"). O contador PULA `status != "entra"` (folha/porta_export.py:328-331), entao os dias de col882 nao sumiram: seguem divergentes FORA do portao. LOGO a mudanca de 1 para 7 na 09 e de DADO: fechamento novo e/ou RETENCAO que caiu. Quem retinha e a porta `furo_espelho`, que le `motivos_retencao_celula` -- CELULA, nao contador (folha/export.py:914 prova que turnos_abertos/inconsistencias sao IGNORADOS desde HX-BORDA-CELULA, e por isso col499 ENTRA com 4 turnos abertos e 10 inconsistencias) --, e os fechamentos de col290 (#4623, 30/09 16:57) e col146 (#4927, 28/09 00:46) JA EXISTIAM em 03/10: o que caiu foi a retencao, ata lavrada entre 03/10 e 11/10. A MAGNITUDE do delta segue SEM DONO e nao se afirma aqui: os DOIS arquivos de 03/10 discordam -- r4_pares_20261003.txt (15:34), que e o que produziu o "1 na 09 / 6 na 10" deste campo, diz emp2 147/58/12, e sob ELE o crescimento e **+2 na emp2 e +1 na emp3**, CONSISTENTE com os tres colabs novos (col290 e col499 na emp2, col146 na emp3); r4_pares.txt (00:09) diz emp2 143 na 09 e 15 na 10, irreconciliavel com os 156 do outro na 10. QUAL ata derrubou a retencao de cada um, e qual dos dois arquivos de 03/10 mediu outra pergunta, ficam na FILA -- a sombra so tem o estado de HOJE. O par 4 medido tambem FORA do universo do TXT: 607 fechamentos na 09 e 572 na 10, 100% batendo com tolerancia de 0,02 h. Universo do TXT, PERGUNTADO em 11/10: **221 na 09** (emp1 1, emp2 149, emp3 59, emp4 12) e **19 na 10** -- este campo dizia 214 e 21, de logs/e6_cauda2c/r4_pares.txt (que diz emp2 143), enquanto o r4_pares_20261003.txt do MESMO dia dizia emp2 147: o universo tambem andou e tambem nao tinha dono. Os OUTROS contadores da MESMA chamada: oito em ZERO nas duas competencias, e gravado_discorda_da_propria_grade = 1 na 09 (em 03/10 esse 1 era o col305 da clausula (b); QUEM e hoje nao foi reaberto -- ESMERIL-DO-MARCO). Selo VERDE, `falhas=0`, sem allowlist | ZERO em cada par; o que nao for zero vira item da fila 1, maior primeiro | logs/e6_cauda2c/r4_pares.txt, e o contador em logs/placar_estrutural/r4_contador_previsto_cego_20261004.txt (a funcao REAL medir(), nao sonda paralela; a sonda que a executa esta em logs/sombra/r4_contador_previsto_cego_20261004.py) ao lado da medicao honesta anterior em logs/placar_estrutural/r4_previsto_cego_autoridade_20261004.txt, que ela reproduz colab por colab. QUATRO dos seis pares JA tinham comando (selo_leitores_no_mesmo_numero, tolerancia ZERO e sem allowlist) e o par espelho x DiaPago e a 7a testemunha de folha/porta_export.py. Os dois que faltavam foram construidos: par 4 (ORM puro) e par 6 (api/tests/test_r4_par6_app_le_a_tela.py, AST, zero montagem propria -- VERDE). OS TRES REDs de 02/10 23:55 SEGUEM ABERTOS, e desde 03/10 15:4x tem DONO, NUMERO e FROTA -- cada um pelo juiz do seu NIVEL (o oraculo de dia foi importado, nunca copiado; juiz novo = 0): (a) col935 emp2/09, 1 dia (05/09) -- O RED SEGUE ABERTO, e o que envelheceu foi a MEDICAO de 10/10 22:3x: ela comparava CAMPO com CAMPO -- leu `minutos_realizados` do espelho (666,0) contra o pago do dia (665,9896) e publicou 0,01 min --, e a propria prova dela se denuncia na linha "fonte minutos_realizados". PERGUNTADO AO CONTADOR em 11/10 na sombra, que e quem o R4 mede: **10,97 h x 11,10 h = 0,13 h = 7,8 min**, contra tolerancia de 1,2 min (0,02 h). E a BORDA INVERTE QUEM DISCORDA DA BATIDA: as batidas sao 18:52 E e, no dia seguinte, 00:45 S / 01:45 E / 06:58 S -- soma crua 353 + 313 = 666 min, EXATAMENTE o gravado (11,0998 h = 665,99 min); quem esta 7,73 min ABAIXO da batida crua e o ESPELHO (658,27 min), e POR QUE nao esta medido. A bissecao dos 18 commits desde ca2d50d9 (03/10 00:09) CAI SO PARA ELE -- os dois lados dao o mesmo numero em 03/10 e em 11/10 -- e SEGUE ABERTA, maior, para os SEIS casos NOVOS. No mesmo dia-colab segue o defeito da familia do O48: DiaPago#93555 tem horas_trabalhadas=11,0998 com min_prev=0,0 e min_real=0,0, num dia SEM CelulaDia e FORA do vinculo (EC#1186 e admissao 07/09) -- dono do DIA e CADASTRO, dono da LINHA e ESTRUTURA (L-099). OS SEIS CASOS NOVOS DA 09, com dono ESTRUTURA e na ordem que a `meta` manda (maior primeiro): col290 20/09, espelho 12,00 h x gravado 0,00 -- BORDA DA JANELA, classe NOVA e nao a do O48: 20/09 e o ULTIMO dia da competencia, a entrada e 19:00 e a saida e 21/09 07:00, FORA da janela 21/08-20/09; o espelho atribui o turno inteiro ao dia 20 e o DiaPago#97762 grava 0,0 com min_prev 720 e celula#25538 trabalha=True. E A BORDA TEM DOIS LADOS, medido em 11/10 03:0x: o dia 21/09 -- que e da competencia 10, JA LAVRADA (FechamentoMensal#5339, previsto_em 09/10 06:45, 15 linhas dia/motor) -- NAO TEM NENHUMA linha de DiaPago, entao as 12 h desse turno nao estao gravadas em NENHUMA das duas competencias; e a 10 tambem nao as acusa, porque a entrada (20/09 19:00) cai fora da janela dela e o par compara 0 com 0 (prova r4_par6_col290_destino_na_10_20261011_0304.txt). col146 08 e 14/09, espelho 9,00 e 8,99 h x gravado 14,99 e 14,89 -- PAREAR EM FATIA DE 1 DIA: as batidas do dia sao 06:30 SAIDA e 21:30 ENTRADA e a seguinte e 09/09 06:30 SAIDA, entao o turno real e 21:30->06:30 = 9 h; o gravado pareou a cauda da vespera com a cabeca do dia num turno de 06:30->21:30 = 14,99 h, em dia que a celula diz trabalha=False e o juiz do previsto diz 0 min -- ~11,9 h A MAIS, ja dentro do TXT VIGENTE da emp3. col499 24/08, espelho 4,01 h x gravado 0,00 -- O48 LITERAL: o DiaPago#104031 tem minutos_realizados=241 (que E 4,01 h, certo) e horas_trabalhadas=0,0, dois campos da MESMA linha se contradizendo; mais 26 e 30/08 com 1,8 e 3,0 min, cross-meia-noite com min_real 660 exato (segundos/arredondamento, nada mais afirmado). A 09 esta EXPORTADA (ExportacaoDominio vigentes #27 emp2, #24 emp3, #25 emp4) e e PROIBIDO tocar o gravado dela em PROD (RECALC-09): a diferenca entre o que foi PAGO e o que passa a valer e decisao dele, com os dois numeros, nunca cura por codigo -- e e PROIBIDO mexer na tolerancia para o numero cair (L-099). NENHUM dos sete e curado neste marco. PROVA: logs/placar_estrutural/r4_par6_20261011_0223.txt (a frota pelo contador), r4_par6_os_sete_20261011_0156.txt, r4_par6_dono_dos_novos_20261011_0237.txt (dono por caso), r4_par6_quando_lavrou_20261011_0238.txt (as datas), r4_par6_universo_e_borda_20261011_0244.txt (status de hoje e a batida seguinte), r4_par6_quando_20261011_0331.txt (o gravado nao se moveu: 0 de 11.475), r4_par6_bisect_20261011_0335.txt e _0343.txt (a MESMA funcao em TRES arvores), r4_par6_universo_20261011_0344.txt (classificar_export identico nas duas), e a discriminacao fechada em r4_par6_discriminacao_20261011.txt, r4_dono_col935_20261010_2230.txt, r4_passo2_col935_20261010_2231.txt, e a historia em logs/fila/r4_par6_o_numero_de_10_10_leu_campo_lateral_20261011.txt. (b) col305 emp2/09, minutos_previstos 13.020 (217 h) x grade 0: desligado 24/02 com EC#965 ativa e data_fim=None iniciada 21/07; a lavra e de 28/09 00:45:59 e o registro foi editado 28/09 12:21:34 (LOG#590996, u942) -- o gravado envelheceu 11h36 DEPOIS de nascer certo; fora do TXT por rescisao_modulo_proprio; frota 1/1. (c) col882 emp2/10, **10** dias (eram 6 em 03/10; mais dias decorridos, perguntado em 11/10) e 25 batidas (~66 h) com dia pago 0,0 -- e, desde a cura abaixo, FORA do universo `entra_no_txt`, que e POR QUE o par 6 responde 0 na 10 sem que nenhum dia dele tenha sido curado: unico vinculo EC#1059 terminou 06/09 e NAO cobre a janela, mas as 30 celulas foram geradas 21/09 05:50 pela geradora 1059, regeneradas=0; minutos_previstos=0, horas_trabalhadas=0,00 e classificar_export DIZIA ENTRA (clausula CURADA, abaixo); frota 1 de 19 descobertos, o UNICO com batida -- os outros 18 sao todos situacao=ativo sem demissao (956-967 em bloco contiguo; col644 e col66 nas duas competencias). A CLAUSULA "classificar_export diz ENTRA" ESTA CURADA (04/10): a premissa do `cadastro_zero` em folha/export.py perguntava "existe celula na competencia?" como PROXY de "o cadastro descreve o mes?", e o proxy quebra aqui -- 30 celulas, 15 com trabalha=True e previsto 0 nos 30 dias, porque as celulas sao do vinculo ENCERRADO. A premissa agora e o PREVISTO, lido do juiz declarado escala/utils.py::minutos_previstos_do_dia (juiz novo = 0). DIFF de frota pela FUNCAO REAL (classificar_export na sombra, emp 2/3/4, 09 e 10): UMA linha move -- col882 na 10, entra/None -> fora/cadastro_zero -- e a 09 EXPORTADA fica INTACTA, 0 movem nas tres empresas. O que NAO fecha com isso, e e proposital: os 6 dias de espelho x DiaPago SEGUEM, porque o dono deles e CADASTRO (vinculo nao cobre a janela) e a L-099 proibe curar CADASTRO por codigo; o que muda e que ele para de receber um TXT de ZERO e passa a ter NOME na retencao. Os TRES itens de CODIGO abaixo seguem ABERTOS -- esta cura fecha uma CLAUSULA do RED (c), nao um item: as duas portas (demissao e encerrar vinculo alcancarem celula e fechamento). O TRIPWIRE "ativo com batida e previsto 0" NASCEU em 04/10, e ele e as DUAS coisas que faltavam numa so: contador de frota com esperado 0 (secao 4a, papel LAVRA declarado em config/crons.py, horario em app/docs/CRONS.md) que le testemunha de FORA do gravado -- batida apuravel pelo universo de ponto/turnos.py::batidas_apuraveis e previsto pelo juiz escala/utils.py::minutos_previstos_do_dia, nunca FechamentoMensal.minutos_previstos. escala/services/previsto_cego.py (medir + ultimo_lavrado) + lavrar_previsto_cego (--apply ou nada = dry-run) + C3 na lista Cadastro x Realidade + LEITOR em api/views_mensageria.py::api_mensageria_saude (contadores) -- o molde da casa tem QUATRO pernas, e sem a quarta a chave seria lavrada por cron e lida por ninguem (LEI-AKITA 12). MEDIDO pela FUNCAO REAL em 04/10 08:26: **3 na competencia CORRENTE** (col43 44 batidas/3 vinculos, col882 28/1, col924 46/0 -- os tres sem_vinculo_que_cobre) sobre universo 467 de 518 ativos nao isentos, e **5 na 09** (col43, col391, col924, col942 sem_vinculo_que_cobre + col717 fase_indefinida) sobre universo 480; uniao 6, e col882 e exatamente o 1 que entrava no TXT antes da cura da clausula acima. Os intermitentes ficam FORA por LEI (previsto 0 e o certo neles) e sao CONTADOS no proprio numero -- 7 na corrente, 8 na 09 --, pelo precedente do vigiar_motor_autoridade ("frota ativa nao-intermitente"). O numero NAO e 0 e isso e honesto: o dono dos 6 e CADASTRO, e a L-099 proibe curar CADASTRO por codigo -- eles chegam ao admin pela MESMA fonte do Cadastro x Realidade. A primeira sonda dizia 15 e estava ERRADA duas vezes (media por minutos_previstos_periodo, que nao tem UM leitor em producao, e somava 8 intermitentes), e a propria medir() nasceu dizendo universo 0 com 518 ativos porque o .order_by("timestamp") de batidas_apuraveis entrava no GROUP BY: ausencia de sinal lida como sinal bom, hoje mordida por test_MORDE_o_universo_conta_quem_tem_par. O INSTRUMENTO: gravado_discorda_da_propria_grade NAO compara o gravado com a grade viva -- folha/porta_export.py:88::_gravado_x_grade le grade_do_fechamento(fech), a grade que o PROPRIO gravado carrega, e so acusa quando soma_grade == soma_dias_pagos E escalar != soma_grade: e coerencia INTERNA do FechamentoMensal, pega escalar que envelheceu, nunca grade vazia ou errada. Por isso e mudo no col882 (na competencia ABERTA o ramo nem roda; o par dele compara 0 com 0). Quem viu o col882 foi espelho_x_dia_pago, porque o espelho le BATIDA -- testemunha de FORA do gravado. LIMITE do que se pode datar: EscalaColaborador nao tem NENHUM campo de data, entao mudanca em vinculo so se data por LogAuditoria e a linha editar nao nomeia o campo. CODIGO (fila 1): porta de demissao e porta de encerrar vinculo alcancarem celula e fechamento -- as duas sao dado de VINCULO/ESCALA e esperam o ! (L-009). O tripwire e o contador de testemunha de fora do gravado SAIRAM desta lista em 04/10, nascidos juntos em previsto_cego. DADO: NAO espera ! -- a lei e de 02/10 (PENDENTES_RONALD::folha-zero-vinculo-vencido, respondido, col882 na familia (B) com 64,79 h medidas; caminho (a), so Pauta DP, nenhuma porta nova). O ROTEAMENTO ESTA INERTE, medido: as 7 pautas daquele censo (#922,#923,#924,#926,#927 col882,#928,#929) estao todas com lido_em NULO, feito_em NULO e prazo=None, nenhuma aberta em 36 h, dentro de 759 pautas abertas de 957 -- pauta sem prazo e nao lida e a familia do "silenciar exige prazo + tripwire + item de fila". col305 tem ZERO pautas: nao e (A) sem vinculo nem (B) vinculo vencido, e vinculo ABERTO e ativo iniciado 5 meses APOS a demissao, 1/1 na frota e fora do TXT. PROVA: logs/placar_estrutural/r4_pares_20261003.txt, r4_reds_20261003.txt, r4_quando_20261003.txt, r4_frota_vinculo_20261003.txt, r4_pautas_20261003.txt, r4_cadastro_zero_diff_20261004.txt (o DIFF de frota da cura), e a remedicao de 11/10 em r4_par6_20261011_0223.txt, r4_par6_universo_col882_20261011_0215.txt e r4_par6_linha_ou_zero_20261011_0157.txt. O INSTRUMENTO TEM UMA LINHA DE FILA ABERTA, e ela nao e deste marco: folha/porta_export.py:81 colapsa AUSENCIA e ZERO -- `lin is None` e uma linha zerada chegam ao contador como o MESMO 0,0 --, e e por isso que lavratura PARCIAL (col882: 10 dias com batida apuravel e nenhum DiaPago, contra 6 linhas dia/motor na competencia) passa sem nome: colabs_sem_lavratura pergunta "NENHUMA linha no periodo". A cura e contador PROPRIO (dia com batida apuravel e sem DiaPago de nenhum tipo, esperado 0, dono ESTRUTURA), nunca fallback no comparador (LEI-AKITA 1 e 2). Linha em logs/fila/porta_export_81_ausencia_e_zero_dao_o_mesmo_numero_20261011.txt |
| **R5** | idempotencia e determinismo de frota: rejulgar o cartorio 2x e relavrar/recalcular 2x, e a segunda rodada nao muda nada | A LEI FECHA: 2a rodada = ZERO em celula, chamado, DiaPago e hash do FechamentoMensal (competencia 10, empresas 2/3/4, sombra). O CONTEXTO da 1a rodada e que doi: 9.062 DiaPago NASCERAM, 7 morreram, 83 mudaram, e 82 FECHAMENTOS mudaram -- nao e falta de idempotencia, e ATRASO de lavratura, o mesmo fato do R6. LIMITE: a rodada usa `processar_cartorio --apply` SEM `--forcar`, entao o caminho do --forcar (que rejulga mesmo com impressao igual) NAO esta nesta medicao | diferenca ZERO na 2a rodada em celula, ata, chamado nascido ou morto, DiaPago e hash do FechamentoMensal | logs/r5_idempotencia/r5_2345.txt (+ _completo.txt). E os 13 chamados do --forcar tem DOIS produtores, medidos: 9 em 17:51-17:54 (o --forcar) e 4 em 18:00:1x no batente do */5 (o cron, em pares por colab); os 7 orfao_14h nasceram resolvido com celula=None |
| **R6** | contratos N/20 com o que falta em cada celula e a ordem de fechar; e REATIVIDADE -- zero passo manual depois de corrigir um cadastro | REATIVIDADE: ZERO passo manual no caminho de UM colab, medido na sombra (col221, competencia 10: hash 3a5da35a -> 3a42920e sem comando nenhum). Resta o LOTE. CONTRATOS: a frase do juiz, VERBATIM -- "contratos_estruturais: 19/20 verdes" (20 declaradas). 19/20 em 07/12 10:3x: (chamado, um juiz por pergunta) verde (logs/CADEIA-DO-CONTRATO-20/p4_c3). REMEDIDO 26/11 08:4x pela funcao real na copia do F1 (DIA-DA-BATIDA-JUIZ-UNICO): a celula (turno/marcos, um juiz por pergunta) CAIU de proposito -- a catraca por sitio do ponto/tests/test_contract_no_batida_date.py::REGISTRO tem 102 sitios J (65 funcoes) que derivam o dia da batida fora do juiz ponto/turnos.py::dia_das_batidas; 19/20 em 26/10 21:1x: a celula (chamado, um escritor por entidade) VOLTOU -- trilha_x_banco 210 -> 0 em prod pela porta, causa (reentrada) curada em b4bd51ad; 18/20 em 26/10 18:2x, quando ela CAIU -- a trilha da porta diverge do banco em 207 de 18.744 chamados (vigia trilha_x_banco, causa aberta; prova em logs/placar_estrutural/contratos_20261026_1825.txt); 19/20 em 26/10 de manha pelas funcoes REAIS na celula escala (E4 parte 5; logs/placar_estrutural_contratos_20261026.txt); 18/20 em 25/10 (logs/placar_estrutural/contratos_20261025.txt; ate 25/10 esta linha dizia 15/20 e 17, copia de 08/10, porque o selo prometido abaixo NAO existia -- agora existe: core/tests/test_selo_r6_frase_do_juiz.py) -- o N/20 por `core.contratos_estruturais.linha_do_placar()` e o 17 por `::declaradas()`, que e quem responde ESSE numero (o rascunho creditava os dois a `linha_do_placar()`); prova em logs/placar_estrutural/contratos_20261008.txt. A FRASE E COPIADA DO JUIZ PORQUE DAQUI NAO SE CHAMA O JUIZ, e isso e MEDIDO, nao preferencia: `bin/gerar_estado.py:137` poe so `raiz/bin` no sys.path e carrega ESTE arquivo por caminho, e este arquivo nao importa UM modulo do PROJETO (medido por AST em 10/10: o unico import e `datetime` da stdlib, linha 31 -- esta nota dizia "zero" e o zero era do que IMPORTA para o mecanismo, nao do total) -- um `from core import contratos_estruturais` aqui levanta ModuleNotFoundError, o `except` de `_placar_estrutural` o engole e o placar PRINCIPAL do ESTADO vira "_indisponivel_": as SEIS linhas somem em silencio para publicar uma. QUEM IMPEDE A COPIA DE ENVELHECER E O SELO, nao a boa vontade: ele exige a frase AQUI inteira, entao no dia em que uma celula fechar esta linha fica VERMELHA ate alguem remedir -- o contrario de envelhecer em silencio, que e exatamente o que ela fez entre 05/10 e 08/10, dizendo 14/20 com o juiz em 15/20 desde `b4372615`. QUEM PUBLICA O N/20 E UM SO: `core/placar_tickets.py:213`, no contador `contratos_estruturais` do topo do TICKETS, e ele esteve CERTO todo o tempo -- o que aqui havia era a SEGUNDA VERDADE, a mesma forma do `# 22` em comentario que L-100 matou neste mesmo arquivo. ESTA LINHA DIZIA 13 e ela envelheceu NO ITEM (2) ABAIXO, que previa +2 e entregou +1: a celula **turno/marcos x um juiz por pergunta** FECHOU no marco da CELULA-TURNO-FECHA (05/10), e a de **celula/precedencia** NAO foi com ela -- o que fechou turno foi APAGAR o sitio (L-111, aval dele 05/10 09:0x), e apagar o sitio nao responde o que celula/precedencia ainda pergunta: ela espera a relavratura. Previsao de +2 que vira +1 nao e meia-correcao, e um numero que se remede: quem o disse foi `verdes()`, nao esta nota. ESTA LINHA DIZIA 12, e ela envelheceu NO PROPRIO +1 QUE PREVIU: o item (1) abaixo -- ausencia/ferias x juiz -- FECHOU em `c1a1f7b6` (SITUACAO-VIGIA-E-PORTA, 03/10 ~20:4x), e `PENDENTES["ausencia/ferias"]` agora e **0** na fonte. Nao se descobre isso lendo a nota: descobre-se chamando `verdes()` (LEI-AKITA 8). Faltam **7** atingiveis, nao 8. O RED de ">= 12/22" do CONTRATOS-14 (O35, 25/09) ESTA ALCANCADO, e o placar dizia 8. Faltam **5** atingiveis desde 08/10, nao 6 -- e o numero e `total() - verdes()`, com as cinco nomeadas uma a uma em logs/placar_estrutural/contratos_20261008.txt. O TETO E 20, E AGORA E O DENOMINADOR: (chamado, parametro) e (escala, parametro) sao PROIBIDAS de existir por "familia sem campo editavel nao tem celula", a segunda desde o O124 (03/10), e L-100 (lei dele, 03/10 08:13) mandou o TOTAL DESCONTA-LAS -- 20/20 passa a ser alcancavel e os que faltam sao de verdade. A ordem sai do TAMANHO da allowlist MEDIDA, nao da nota: (1) ausencia/ferias x juiz **FECHADA** (`c1a1f7b6`, 03/10) -- era o `!` de 03/10 14:1x (Colaborador.situacao e LAMPADA; a impressao era _gravar_colab em ponto/views.py), e o pendente da familia foi a 0 pelo vigia dos DOIS sentidos + a porta com selo de idempotencia; (2) turno/marcos x juiz **FECHADA** em 05/10 (CELULA-TURNO-FECHA): `PENDENTES["turno/marcos"]` saiu de 23 sitios para **()**, e o ultimo deles morreu porque a FUNCAO morreu -- `escala/utils.py::minutos_realizados_do_dia` foi APAGADA com lapide, e os 6 testes que a sustentavam com ela, pelo `!` da **L-111** (*"sitio com zero chamador de producao AINDA responde enquanto existir no codigo"*). Quem deu o RED foi o selo da propria casa (`test_MORDE_pendente_curado_sai_da_lista`), e um caso novo passou a medir EXISTENCIA por AST ao lado do que mede CHAMADA; a autoridade da familia e `ponto/turnos.py::realizado_do_dia`. **ESTA NOTA PREVIA +2 E SAIU +1, e o motivo nao e meia-correcao**: as duas celulas tinham o mesmo sitio, mas nao a mesma CONDICAO -- celula/precedencia tem allowlist ZERO desde a BUG-145 e segue `verde=False` DE PROPOSITO, porque allowlist zero e UMA das duas condicoes dela e a outra -- o numero chegar ao GRAVADO -- so se cumpre na relavratura (a impressao do cartorio nao hashea a grade, `ponto/services/cartorio.py:93-106`). Verde ali seria selo falando por efeito que ainda nao houve; (3) folha/export x juiz, PENDENTES_FECHAMENTO = **13**, **8** deles dinheiro (4 tela + 1 cobranca), e eles tem FORMA: nao sao sitios avulsos, sao **4 PERGUNTAS** -- aprovar/trancar 6, o que "fechado" quer dizer 4, qual FechamentoMensal e o de hoje 2, ja foi entregue 1 -- e 7 dos 13 moram em `ponto/views.py`. A QUINTA PERGUNTA MORREU em 04/10 e as DUAS saidas tem motivos DIFERENTES: **K5** (*"qual e a competencia encerrada?"*) foi a **0** com uma cura e uma CORRECAO DE ARQUIVO -- `folha/services/ranking_he.py::competencia_mais_recente` escolhia a competencia por `FechamentoMensal.order_by(-ano,-mes).first()` e caiu com a premissa dela (o recalculo POR EVENTO grava durante a competencia: medido em 04/10, a regra propria devolvia 10/2026 com 572 linhas PARCIAIS contra 09/2026 do juiz, 607 linhas, encerrada em 20/09 -- o copiloto rankeava HE de meia competencia), e `holerite/matriz.py::_limites` SAIU POR ESTAR MAL ARQUIVADO, nao por cura: ele responde "quem pertence ao universo", nao "qual e a encerrada", e a autoridade disso e o DOMINIO, que paga por mes CIVIL -- 16 de 19 admitidos 21-31/08 (que a janela 21-20 excluiria) tem o holerite de 08, contra 1 de 17 demitidos 21-31/07 (que ela incluiria). ESTA LINHA DIZIA 19 e 9, e os dois numeros cairam pelo MESMO ato: a pergunta **K8** (*"que FechamentoMensal e o da competencia de hoje?"*), que era a mais barata das cinco, fechou **4 de 6** na raia-k8 -- os 7 defaults de `ponto/views.py` que caiam em `hoje.month`/`hoje.year` passaram a ler o juiz declarado `janela_atual(hoje, <empresa do ato>)[1]`, e o par `data_turno__month`/`data__month` do painel virou `janela_fechamento(...)` em RANGE. **OS 2 QUE FICAM NAO SAO RESTO DE K8: sao outra classe** -- `_pa(mes, ano, 2)` e ENVELOPE declarado sobre os cortes [2..28], com a janela por empresa resolvida DENTRO do laco, e corte 2 nao e mes civil. E O PLACAR **NAO MOVEU**: segue 13 de 20, porque a celula da familia pede allowlist ZERO e sobram 13 -- migrar leitor derruba o CONTADOR, nao a celula. Censo antes em logs/placar_estrutural/r6_fechamento_19_20261004.txt, depois do K8 em logs/placar_estrutural/k8_fechamento_20261004.txt e depois do K5 em logs/placar_estrutural/k5_fechamento_20261004.txt (os 4 que sairam um a um, com a pergunta e a impressao, por `fora_de_autoridade` chamada nas DUAS versoes); (4) chamado x juiz, PENDENTES_CHAMADO JA e 0 e o que segura sao os **24** (eram 27 em 08/10 e 25 em 10/10; medido em logs/placar_estrutural/numeros_do_r6_20261008.txt) de config.crons::JUIZES_POR_VARREDURA (vigia nao julga). REMEDIDO 10/10 pela mesma AST dava **25**, e desceu a **24** em 13/10 pela cura do O258 -- por CURA, nao por mudanca de agenda. O que segura o 24 que o segura tem NOME. Dos dois destinados ao papel `prazo` pela lei dele de 04/10: o `detectar_par_relampago` passou ao papel `prazo` em 27/10, delega a completude a `par_completo` e hoje lavra o sinal C13 na lista do admin. O `flip_automatico` SAIU em 13/10 (O258) e esta linha dizia que ele "espera `corte Ronald: juiz dia_encerrado nasce`" -- o corte VEIO (CORTES.md:151, 10/10, com o predicado corrigido por ele em 12/10 20:0x), o juiz `ponto.turnos::dia_encerrado` nasceu compondo autoridade que ja existia (`turno_aberto_vivo` + `fim_turno`), `ponto/services/flip_auto.py:285` o CHAMA e o cron passou ao papel `prazo` (`PRAZO_DELEGA_A`, cobrada por AST). O numero nao desce por medicao: desce por corte -- e foi o que aconteceu. Fica 1 derivador paralelo da MESMA pergunta (o ramo do dia SEM vinculo de `ponto/supra_juiz.py::classificar_dia`, que a lei de 25/10 15:1x (a) MANTEM pela data; os ramos com turno leem a juiza desde a CASA-CHAMADO-C1), com contador proprio em `ponto/tests/test_contador_teto_por_data_do_dia.py` (ESPERADO=1); (5) chamado x escritor -- ESTA LINHA DIZIA "122 escritas fora de porta em 49 arquivos, em curso na raia wt-esmeril2" e o numero NAO MORA MAIS EM PROSA: a raia o mudou de casa. O VIVO e o teto EXATO por entidade do gate chamados/tests/test_chokepoint_chamado_gate.py, com ALLOWLIST VAZIA -- quem le soma o teto de la; repetir o numero aqui seria a segunda verdade que a L-100 ja matou nesta familia de arquivo (TESTEMUNHA LE, NAO RECALCULA). O teto SO DESCE, e por isso ele prende mesmo sem esta nota; (6) batida x juiz -- a nota da matriz diz "ninguem comecou, nao ha JUIZES[batida] nem PENDENTES[batida]" e ISSO ENVELHECEU DUAS VEZES: as duas chaves existem, a celula ganhou leitor em 12/10 (ponto/tests/test_contract_juiz_batida.py) e o pendente do dinheiro do PAR saiu em 12/10 20:0x pelo corte JUIZ-CALCULAR-PERIODO-NASCE -- JUIZES[batida] declara DUAS autoridades. O TAMANHO DE PENDENTES_BATIDA NAO MORA MAIS NESTA PROSA (dizia "= 2" e a baixa o desmentiu no mesmo dia): quem le soma o teto de test_o_contador_e_o_tamanho_da_lista, pela mesma lei que ja tirou o numero da familia de cima daqui. Verde ainda nao sai, e a allowlist diz por que: sobrou o pendente do "dia em aberto bloqueia a folha?", que e execucao da E2; (7) escala x juiz: as duas chaves seguem ausentes (nem PENDENTES["escala"] nem JUIZES["escala"] -- a unica das 9 familias sem pergunta declarada), mas **ESTA LINHA DIZIA "o UNICO sem censo" e "esse sim cai na TRAVA JUIZ-NOVO", e as duas coisas envelheceram no mesmo dia**: o censo existe desde 08/10 (logs/placar_estrutural/censo_juiz_batida_escala_20261008.txt, medido pelas funcoes reais) e a TRAVA NAO BARRA a declaracao -- MEDIDO pelo grep do proprio selo (08/10): ela ve **56** autoridades contra **54** da base, e as duas a mais tem frase assinada -- e o MECANISMO, que nao envelhece, e que ela cobra frase por FUNCAO e nao por familia, com o excedente assinado. O numero vive no censo, nao aqui. A Q2 se declara por `escala_vigente`, cuja frase ELE assinou em 03/10 (JUIZES-TRES-ASSINATURAS, CORTES.md:119), e a Q3 por `eh_dia_trabalho`, que JA esta na base -- nenhuma string nova. Ficam de fora, como PENDENTES com motivo, os sitios que respondem por conta propria: `ponto/nucleo.py` responde "quem vige neste dia" em DOIS lugares, por `ativa=True` e por "ultima por data_inicio", ignorando a geradora, com o veredito indo ao campo `TurnoMaterializado.dt_fim_previsto` que o cron das */5 le -- e nao aparece em PENDENTES de familia nenhuma, que e por que ele mandou `ponto/nucleo.py:12` PRIMEIRO. O VERDE da celula nao sai da declaracao: depende do O142 (`escala/utils.py::_esc_vigente_do_dia`, obra ja avalizada). A ESCOLHA DO TETO ESTA FEITA e esta linha nao fala mais em 22: das tres saidas que dormiam no PENDENTES_RONALD como `teto-da-matriz-do-estrutural-e-21` (celula vazia verde / TOTAL desconta a familia sem campo / chamado ganha cadastro), L-100 escolheu a SEGUNDA, e o teto virou DERIVADO -- `total()` le `configuracao_efeito.familias_com_parametro()`, a mesma autoridade que decide se a celula pode existir, entao o dia em que o chamado ganhar cadastro o ponto volta sozinho (O135, 04/10) | N = 20 e zero passo manual (o teto saiu de 22 por L-100, 03/10: desconta familia sem campo editavel; quem o responde e core.contratos_estruturais.total()) | logs/placar_estrutural/numeros_do_r6_20261010.txt (o item (4) REMEDIDO em 10/10: a lista em 25 -> 25, a cadeia de delegacao do detector por AST, a cegueira DECLARADA do selo e as duas perguntas de lei que sobraram) + logs/placar_estrutural/contratos_20261008.txt (o **15/20** pela funcao real, com as 5 que faltam nomeadas, as 2 PROIBIDAS reconhecidas por `familias_sem_cadastro()` x `CONTRATOS[-1]` -- a mesma autoridade que o `total()` desconta, nunca uma lista a mao -- e a conferencia `verdes + falta == total` fechando, 08/10) + logs/placar_estrutural/numeros_do_r6_20261008.txt (TODO numero que esta celula publica, perguntado a sua autoridade: 4 dos 8 estavam velhos -- 14/20, 6 atingiveis, 27 da varredura e 122 fora de porta) + logs/placar_estrutural/red_frase_do_juiz_20261008.txt (o RED que evidencia a cura: `SELO=VERMELHO falhas=1`, o juiz em 15/20 e a prosa em 14/20) + logs/placar_estrutural/censo_escritas_20261008.txt (o censo de escritas da arvore VIVA, uma arvore so para portas e sitios: chamado 133 sitios, 12 na porta, **121** FORA em 49 arquivos -- o "antes" do pouso da raia-chamado) + logs/placar_estrutural/contratos_20261005_turno.txt (o **14/20** pela funcao real, com a familia turno/marcos a ZERO pendente e as 6 que faltam nomeadas, 05/10) + logs/r6_dinheiro/red_col221_10.txt (a reatividade) + logs/placar_estrutural/k8_fechamento_20261004.txt (o item (3) depois do K8: os 15 pendentes um a um com zona e pergunta, por `fora_de_autoridade` e `verdes()` chamadas na COPIA mesclada, 04/10 15:0x) + logs/placar_estrutural/k5_fechamento_20261004.txt (o item (3) depois do K5, 04/10 18:0x: 15 -> **13** e a pergunta K5 a ZERO, com os 4 que sairam um a um -- 3 por CURA e 1 por MAL ARQUIVADO -- e o ANTES lido de `git show HEAD:`) + logs/placar_estrutural/contratos_20261004_teto20.txt (o **13/20** pela funcao real, com a aritmetica 7x3+1-2 aberta, as 7 que faltam nomeadas, as 13 verdes uma a uma e as 2 celulas que a lei PROIBE -- O135, 04/10) + logs/placar_estrutural/contratos_20261004.txt (a sonda das 05:4x, quando o denominador ainda era 22: as 19 celulas da MATRIZ + o GLOBAL e os PENDENTES por familia) + logs/placar_estrutural/contratos_20261003.txt (as 21 celulas + o GLOBAL, as allowlists e os pendentes nomeados, 3 sondas completas, sem truncar) + core/contratos_estruturais.py::linha_do_placar e ::total() (o N/20 de hoje) |

### TERMOMETRO (L-114) -- pergunta de VALOR, com cadencia de 7 dias

**veredito do placar: AMARELO** -- termometro vencido (7 dias ou mais sem medir): R1

| | resultado | numero de hoje | medido em | prazo | cadencia |
|---|---|---|---|---|---|
| **R1** | todo dia-colab divergente do E6 recebe UM dono -- ESTRUTURA, CADASTRO ou BATIDA -- pelas autoridades que ja existem, e as tres somam o total | REMEDIDA 24/11 na SOMBRA (dump 05:38), aval REMEDE-R1-ESPELHO-VERDADE-2411-1015: UMA execucao do e6_oraculo por competencia, tabela e CSV do MESMO julgamento (CSV_POR_DONO = tabela nas duas). **10/2026** (21/09-20/10): BATE 7203 de 7521 = 95,8%; divergentes 318 dia-colab / 146 colabs = ESTRUTURA 26 (88,4 h, 16) + CADASTRO 75 (295,0 h, 31) + BATIDA 217 (1021,0 h, 117), SOMA 318 = classes 318. **11/2026** (21/10-20/11, janela inteira): BATE 7372 de 7763 = 95,0%; 391 / 164 colabs = ESTRUTURA 37 (152,9 h, 25) + CADASTRO 79 (315,3 h, 37) + BATIDA 275 (1473,0 h, 129), SOMA 391 = classes 391. Dias impares: 10 -> 361 (148 BATE, 213 DIVERGE; 212 impar no conjunto do dia, 1 so pelo corte do oraculo); 11 -> 435 (155 BATE, 280 DIVERGE; 276 / 4). Sem afirmacao do espelho (o oraculo nao tem contador de nome sem previsao; estes sao os que existem): dia_sem_lavratura_no_espelho 8912 / 8808, dia_isento_ou_ausencia 1878 / 1683, dia_sem_trabalho_ambos 151 / 151, esp_desconta_janela_declarada 258 / 288. ANTES (06/11, 6 partes): 10 -> 303 = 26 + 78 + 199, BATE 95,95%; 11 -> 201 = 9 + 72 + 120 ate o dump de 06/11 (janela PARCIAL, nao comparavel com a de hoje). Lista nominal dos dias ESTRUTURA (26 na 10, 37 na 11) na fonte_do_medido; col950 (1 dia na 11) e colab de teste. O QUE ESTA MEDICAO NAO RESPONDE: causa e destino de cada dia de ESTRUTURA -- cenario na BATERIA ou linha na lista do admin -- nao foram medidos aqui, e nenhum destino e afirmado por esta linha | 2026-12-04 | **VENCIDO** | e6_oraculo por competencia ABERTA 1x por semana E depois de cada pouso de obra de calculo; cada dia de dono ESTRUTURA novo vira cenario na BATERIA ou linha na lista do admin, nunca fica sem destino |

_A data sai do NOME do arquivo da fonte declarada em `fonte_do_medido` (`bin/gerar_estado.py::_medido_em`), nunca do mtime e nunca do proprio placar -- o modulo e puro e data literal nele e PROIBIDA (SELO-SEM-DATA-CRAVADA)._

_Fonte de cada numero em `core/placar_estrutural.py` (campo `fonte`): o placar diz tambem COMO se re-mede, porque numero sem fonte envelhece em silencio -- foi o defeito que o proprio R4 descobriu (o selo existia e ninguem o rodava)._

## PLACAR ESPELHO-VERDADE (programa O54; fecho V0-V4)

| etapa | feitos | itens do programa |
|---|---:|---|
| **E1** PREVISAO INTEGRA | **2/4 = 50%** | selos de frota = 0: vinculo com fim<inicio; 12x36 com 3+ trabalha seguidos; dia de colab ativo sem previsao ou |
| **E3** MOTOR PELO JUIZ | **8/10 = 80%** | o motor le periodos do juiz da batida e jornada do juiz do previsto; DIFF no RELATO + `!` |
| **E4** LEITORES NO MESMO NUMERO | **4/5 = 80%** | selo tela == PDF == fechamento == TXT na frota, 0 divergencia |
| **E5** FECHAMENTO ONLINE | **1/2 = 50%** | fechamento = LEITURA; `recalcular` deixa de existir; so atos persistem |
| **E6** CERTIFICACAO POR ORACULO INDEPENDENTE | **5/8 = 62%** | 0 divergencia nao explicada + 0 dia sem previsao + 0 periodo fora do juiz |

| etapa | item | estado | prova |
|---|---|---|---|
| E1 | nascer com data_fim < data_inicio e RECUSADO pelo banco (nao so pelo servico | FEITO | corte 27/09 02:0x: CHECK `ec_vigencia_fim_nunca_antes_do_inicio` NOT VALID (escala/0041); selo `escala.tests.test_vigencia_constraint_e_o_juiz` (15 ca |
| E1 | o passivo de vigencia impossivel que ja existe -- lista que so encolhe | em curso | O91 FECHADA por corte Ronald 27/09 10:3x ("nao instala"): o cron `lavrar_vigencia_impossivel` -- o contador desta porta -- segue DECLARADO e instalado |
| E1 | celula de trabalho sem previsao valida | em curso | TERMOMETRO R1 24/11: espelho 0 com trabalho no oraculo = 35 (10/2026) e 42 (11/2026, aberta); o previsto_cego nao entrou nesta medida. Chave `esp_zero |
| E1 | qual vinculo vale no dia tem UM juiz (CelulaDia.escala_geradora) | FEITO | O69 aplicada em 09: 654,74 h; `escala/alimentacao.py::vinculo_do_dia`; selo `ponto.tests.test_vinculo_do_dia_pela_celula` (8 casos) |
| E3 | o MARCO manda, nunca o tipo gravado | FEITO | selo `ponto.tests.test_e3_completa_o_marco_manda` + `test_selo_motor_nao_pareia_pelo_tipo_gravado`; aplicada em 09 |
| E3 | jornada do dia vem de minutos_previstos_do_dia, nunca de minutos_jornada | FEITO | HAIKU `jornada_de_fonte_lixo` (lavrar_jornada_lixo, 11 acessos em 4 arquivos) |
| E3 | os leitores de turno tambem perguntam ao juiz da batida (O65) | FEITO | O65 aplicada: dinheiro ZERO, turnos abertos 806 -> 744; selo `SeloLeitorDeTurnoTambemLeAAtaTest` |
| E3 | a jornada pertence ao dia de INICIO, nas tres derivacoes (O76) | FEITO | O76: `MotorBase._dia_do_turno` passa a servir o MotorBase; RED col382 DSR perdido=1 -> ok=1; aplicada 27/09 |
| E3 | o dia que a ata nao explica nao e pago pelo plano B em silencio (O68b) | FEITO | O68b-PAPEL no ar 27/09 13:2x (smoke no worker servido). O motor passou a ser ALIMENTADO com o papel da ata (`turnos_via_autoridade`), e o vao da ata d |
| E3 | colab com turno aberto em massa (o motor nao fecha o par, a tela tambem nao  | em curso | TERMOMETRO R1 24/11: dia impar comparado 361 (10/2026) e 435 (11/2026, aberta); dos impares que DIVERGEM, 32 e 40 fora da faixa piso..teto. Chaves `di |
| E3 | os 30 separados do corte (b) seguem no motor VELHO no gravado de 09 | **espera Ronald** | remedido pelo chat 24/10 (leitura do HEAD): a 09 esta com o Gabriel (AVAIS #2) |
| E3 | a ata do intermitente (coluna posicional, sem marco) tambem da o papel (O84) | FEITO | O84 commitada 27/09 14:5x (`b93b05b0`), suite 8.452 OK. `periodos_do_dia` aprende a forma `·I1..·In` que `escala/utils.py:962` ja escreve COM o papel; |
| E3 | o motor nunca altera os objetos que recebe -- mesma entrada, mesmo resultado | FEITO | O89 no ar 27/09 10:02 com a L-093. `_copia_de_trabalho` em 4 sitios; o pareador carimbava `_intra_dur`/`_eco_flush` na Batida do chamador e o fechamen |
| E3 | no turno partido sem intervalo declarado, a volta da pausa nao e atraso (O73 | FEITO | remedido pelo chat 24/10 (leitura do HEAD): `ponto/motor_calculo_v2.py:2468` + selo `ponto/tests/test_o73_volta_do_intervalo.py` |
| E4 | o cartao PDF desenha o mesmo que a tela | FEITO | `pdf_x_espelho_divergentes` = 0 em 199 colabs (sombra, pos-O69) |
| E4 | o cartao e o TXT no mesmo numero | FEITO | `cartao_x_txt_divergentes` = 0 na competencia 09 |
| E4 | o topo do cartao e a SOMA das linhas | FEITO | RE-MEDIDO 28/09 01:1x, depois da O96 e do recalculo inteiro de 09: **19 -> 18 divergentes >1 h no universo do TXT (205)**, e o unico curado (col843) f |
| E4 | colunas Atraso e Saida antecipada lendo a folha (O51b) | FEITO | remedido pelo chat 24/10 (leitura do HEAD): `templates/ponto/espelho.html:255` (B1) le `dia.rubricas` |
| E4 | o tipo de escala exibido sai da DEFINICAO, nao do rotulo gravado | em curso | remedido pelo chat 24/10 (leitura do HEAD): falta a pilula de `templates/escala/tipos_lista.html:42` ler `desenho_do_turno` -- fila 2, tela |
| E5 | a 09 lida da celula, sem gravado envelhecendo | em curso | remedido pelo chat 24/10 (leitura do HEAD): O48 passo 6 no ar 19/10; falta o status encerrado |
| E5 | todo toque em competencia exportada deixa trilha (L-113 cl.1) | FEITO | queda da recusa em 10/10 pelo `!`: `recalcular_fechamento_mes` nao levanta mais, e o `logger.warning` dele carimba competencia, empresas e motivo em T |
| E6 | calculador independente do motor, dia a dia | FEITO | `/tmp/e6b.py` roda e publica CSV; metodo VALIDADO em 27/09 (erro real no campo comparado, medido em 1,0 h contra vao de 87 h) |
| E6 | com batidas COMPLETAS, espelho e oraculo batem (divergencia aqui e bug nosso | em curso | TERMOMETRO R1 24/11: todo dia comparado, impar incluso, bate 95,8% (7203/7521) na 10 e 95,0% (7372/7763) na 11; ESTRUTURA 26/88,4h/16 e 37/152,9h/25.  |
| E6 | dia de batidas IMPARES aparece EM ABERTO com o que falta, nunca com numero | FEITO | remedido pelo chat 24/10 (leitura do HEAD): R3 com 0 dia mudo, O130 `d1689254` |
| E6 | a 09 so exporta colab certificado pelo oraculo | em curso | TERMOMETRO R1 24/11: colabs divergentes (uniao) 146 na 10 = E16/C31/B117 e 164 na 11 = E25/C37/B129 (colabs por dono; um colab pode ter mais de um don |
| E6 | o oraculo compara contra espelho INTEGRO, nao contra o builder | FEITO | remedido pelo chat 24/10 (leitura do HEAD): O81 fechada 28/09, builder 96 -> 0 |
| E6 | dia de batida impar nao fica fora da certificacao em silencio | FEITO | TERMOMETRO R1 24/11: impares comparados 361 = 148 batem + 213 divergem (10) e 435 = 155 + 280 (11); dias excluidos antes da comparacao nao medidos. Do |
| E6 | o piso de horas que o oraculo acusa tem causa por colab | em curso | TERMOMETRO R1 24/11: donos fecham o total -- 26+75+217 = 318 de 318 (10) e 37+79+275 = 391 de 391 (11); causa dos 26+37 de ESTRUTURA nao nomeada aqui  |
| E6 | hora de folga trabalhada sem escala certa entra em horas_trabalhadas | FEITO | aplicada em 09: +431,90 h em 11 colabs, HE em zero, 0 saem do TXT; reversao logs/apply_folga_antes.json |

**E6 -- calculador independente (`/tmp/e6b.py`), ultima rodada 2026-12-04 21:59 (sombra 2026-12-04T03:39):** **95.5% dos dias BATEM** (ate 10 min) em 7811 dias comparados; 157 colabs com divergencia.

## painel da sessao (ultimas 40 linhas)

```
     1653608 bash /home/ronald/saas-hasner/logs/PREVIEW-REOFERECE-RECUSADA/lanca.sh
     1778260 bash logs/O121/construtor_t9/lanca.sh
     … +22 lines
  ⎿  (file diff unavailable for this command; 1 file changed)
  ⎿  Allowed by auto mode

  Ran 1 shell command

● A bateria do cb1 fechou verde: 143 selos numa rodada só, sem nenhuma queda. Largou às 02:34 e durou 48 min. Os três verificadores do
  opus final já estão lendo, um por obra. Com as três aprovações, faço o merge e o deploy.

  O que esperava a bateria começou sozinho:
  - Codex: o construtor da O121 (t9) e a conferência da fatia nova da PORTA.
  - Sombra, um de cada vez: os DIFFs do teto e da DIA e quatro medições. Nada larga entre 05:20 e 07:30 no DIFF do teto, então ele
    pode ficar para depois das 07:30 se a fila demorar.

  Achado em 5 dias da comp 12 (colaboradores 727, 922 em dois dias, 220 e 474), por leitura em produção:
  - A batida perto da hora prevista de saída, já depois da meia-noite, ficou no dia seguinte.
  - O turno fecha antes da hora e o dia aparece como furo.
  - Exemplo: o 474 tinha saída prevista para 01:00 e bateu 01:00:06 em 18/12, mas a batida foi para o dia 18, e não para o turno do
    dia 17.

  Parece o mesmo defeito que a DIA corrige, mas ainda não provei. Confiro no DIFF dela antes de mandar esses dias para a lista do DP.

  A primeira sonda desses dias falhou por erro meu no tratamento da hora. Corrigi e refiz, e nada foi gravado.

✻ Waiting for 3 background agents to finish
                                                                                              ✔ Update installed · /restart to apply
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯ aval Ronald: RETOMA-VAGA: zero construtor Codex ha 15 min. Leia o topo do RELATO e despache toda obra da ORDEM VIVA com passo
  andavel (PAREI ! ou lei segura so a propria obra; comboio primeiro). Segue a fila; PAREI so em lei ou !

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  ctx 164k 7d 5%
  ⏵⏵ auto mode on · 4 background tasks

  ● main
  ◯ verificador  Conferindo CORTES.json no laudo final                                                         46s · ↓ 121.2k tokens
  ◯ verificador  Lendo chamadores da trava em regua.sh                                                         46s · ↓ 103.1k tokens
  ◯ verificador  Verificando emendas do CLAUDE.md contra CORTES.json                                           46s · ↓ 127.3k tokens
```
