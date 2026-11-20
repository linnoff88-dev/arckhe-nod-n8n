# nod-n8n â€” kit de leitura e primeiros passos

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![nod-n8n](guia/assets/banner.jpg)](https://inematds.github.io/nod-n8n/guia/)

## O que Ã©

O Nod Ã© um agente pessoal grÃ¡tis e de cÃ³digo aberto da equipe da n8n, que roda no seu computador com o modelo que vocÃª escolhe. Ã‰ para quem quer ajuda com tarefas como resumir e-mails, preparar reuniÃµes e acompanhar pendÃªncias. Este kit entrega dicas, tarefas prontas, checklists e um checador de servidor para comeÃ§ar com limites claros. VocÃª precisa de um computador Mac, Windows ou Linux compatÃ­vel e de um modelo: assinatura ChatGPT Plus/Pro, chave de API ou modelo local.

## ðŸ“– Guia de uso

https://inematds.github.io/nod-n8n/guia/

Material educativo do INEMA, pÃºblico e gratuito. A documentaÃ§Ã£o diz que Nod Ã© um agente pessoal open source da equipe da n8n, com workspace e browser prÃ³prios. EstÃ¡ em prÃ©via de pesquisa. A base deste kit Ã© a documentaÃ§Ã£o oficial clonada. A instalaÃ§Ã£o privada numa VPS foi verificada separadamente; veja [VPS.md](VPS.md). Veja [FATOS.md](FATOS.md), F01â€“F02.

- [FATOS.md](FATOS.md): afirmaÃ§Ãµes, nÃºmeros e caminhos de origem.
- [DICAS.md](DICAS.md): 25 dicas com fontes e pegadinhas.
- [TAREFAS.md](TAREFAS.md): 12 pedidos com aprovaÃ§Ã£o e risco.
- [COMPARA.md](COMPARA.md): comparaÃ§Ã£o limitada ao que a doc afirma.
- [Desktop](checklists/instalar-desktop.md), [servidor 24/7](checklists/servidor-24h.md) e [seguranÃ§a](checklists/seguranca-primeiro-dia.md): checklists.
- [Verificador](ferramentas/checar_servidor.sh) e [teste](ferramentas/test_checar_servidor.sh): conferÃªncia local, sem instalaÃ§Ã£o.


## O processo, do inÃ­cio ao fim

1. Leia FATOS.md e suas ressalvas. A data de lanÃ§amento e a versÃ£o do contexto nÃ£o foram confirmadas nas pÃ¡ginas consultadas.
2. Escolha desktop ou servidor e leia o checklist correspondente.
3. Para servidor, siga [VPS.md](VPS.md). O [script SSH](ferramentas/nod_vps.sh) confere requisitos remotos e instala com acesso privado por tÃºnel.
4. Use `bash ferramentas/nod_vps.sh instalar usuario@host --chave ~/.ssh/sua_chave`. Depois abra o tÃºnel com `tunel` e consulte o token com `token`, no seu terminal. FaÃ§a o onboarding com sua conta.
5. Revise privacidade, modelo, permissÃµes e limite de gasto no checklist de seguranÃ§a.
6. Escolha um pedido de TAREFAS.md, substitua os campos e confira o resultado em Usage.
7. SÃ³ depois amplie as conexÃµes, revise memÃ³ria e configure rotinas; mantenha backup no servidor.

Os passos de produto remetem a FATOS.md, F03â€“F18, F24â€“F35 e F44â€“F64. O onboarding, os modelos e as conexÃµes sÃ£o etapas para vocÃª executar com sua conta.

## Conferir as ferramentas

```bash
bash ferramentas/test_checar_servidor.sh
bash ferramentas/test_nod_vps.sh
bash ferramentas/checar_servidor.sh
```

O verificador Ã© sÃ³ leitura e nÃ£o executa Docker, instala pacotes, usa sudo ou acessa rede. Confere o disco do diretÃ³rio atual. Usa GB decimais para comparar os valores da doc: 8 GB = 8.000.000.000 bytes e 50 GB = 50.000.000.000 bytes. Essa conversÃ£o Ã© uma convenÃ§Ã£o do kit; a doc nÃ£o especifica GB versus GiB.

Docker e Compose sÃ£o conferidos por metadados de pacotes instalados (dpkg ou RPM) e presenÃ§a do comando Docker. InstalaÃ§Ãµes manuais ou Docker Desktop podem exigir conferÃªncia separada: versÃ£o nÃ£o confirmada gera FALTA. O requisito Ã© Compose v2 ou mais novo: o plugin usado por `docker compose`, com versÃ£o principal â‰¥ 2 (por exemplo, 5.2.0). Compose 1.29 gera FALTA. O script nÃ£o valida o daemon, modo Linux, permissÃµes de uso ou a versÃ£o efetivamente carregada por um plugin manual. PRONTO Ã© sÃ³ resultado das verificaÃ§Ãµes implementadas, nÃ£o validaÃ§Ã£o operacional do Nod.

Para simular sem ler a mÃ¡quina, use `CHECAR_FAKE=1` e as variÃ¡veis `CHECAR_FAKE_ARCH`, `CHECAR_FAKE_CORES`, `CHECAR_FAKE_MEM_BYTES`, `CHECAR_FAKE_DISK_BYTES`, `CHECAR_FAKE_DOCKER_VERSION`, `CHECAR_FAKE_COMPOSE_VERSION`, `CHECAR_FAKE_OPENSSL` e `CHECAR_FAKE_HASH`. Os dois Ãºltimos aceitam `1` (presente) ou `0` (ausente). O teste mostra exemplos. SaÃ­da: OK/FALTA por item; resumo PRONTO com cÃ³digo 0 ou FALTA com cÃ³digo 1.

Fontes oficiais: [Nod](https://nod.n8n.io), [documentaÃ§Ã£o](https://nod.n8n.io/docs/) e [cÃ³digo oficial](https://github.com/n8n-io/nod). O cÃ³digo do Nod nÃ£o faz parte deste repo.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>