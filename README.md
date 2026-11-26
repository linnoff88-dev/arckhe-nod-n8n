ï»¿# nod-n8n ê¢â¬â kit de leitura e primeiros passos

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![nod-n8n](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

## O que êÂ©

O Nod êÂ© um agente pessoal grêÂ¡tis e de cêÂ³digo aberto da equipe da n8n, que roda no seu computador com o modelo que vocêÂª escolhe. êâ° para quem quer ajuda com tarefas como resumir e-mails, preparar reuniêÂµes e acompanhar pendêÂªncias. Este kit entrega dicas, tarefas prontas, checklists e um checador de servidor para comeêÂ§ar com limites claros. VocêÂª precisa de um computador Mac, Windows ou Linux compatêÂ­vel e de um modelo: assinatura ChatGPT Plus/Pro, chave de API ou modelo local.

## ê°Å¸ââ Guia de uso

https://linnoff88-dev.github.io/arckhe-/guia/

Material educativo do ARCKHÉ, pêÂºblico e gratuito. A documentaêÂ§êÂ£o diz que Nod êÂ© um agente pessoal open source da equipe da n8n, com workspace e browser prêÂ³prios. EstêÂ¡ em prêÂ©via de pesquisa. A base deste kit êÂ© a documentaêÂ§êÂ£o oficial clonada. A instalaêÂ§êÂ£o privada numa VPS foi verificada separadamente; veja [VPS.md](VPS.md). Veja [FATOS.md](FATOS.md), F01ê¢â¬âF02.

- [FATOS.md](FATOS.md): afirmaêÂ§êÂµes, nêÂºmeros e caminhos de origem.
- [DICAS.md](DICAS.md): 25 dicas com fontes e pegadinhas.
- [TAREFAS.md](TAREFAS.md): 12 pedidos com aprovaêÂ§êÂ£o e risco.
- [COMPARA.md](COMPARA.md): comparaêÂ§êÂ£o limitada ao que a doc afirma.
- [Desktop](checklists/instalar-desktop.md), [servidor 24/7](checklists/servidor-24h.md) e [seguranêÂ§a](checklists/seguranca-primeiro-dia.md): checklists.
- [Verificador](ferramentas/checar_servidor.sh) e [teste](ferramentas/test_checar_servidor.sh): conferêÂªncia local, sem instalaêÂ§êÂ£o.


## O processo, do inêÂ­cio ao fim

1. Leia FATOS.md e suas ressalvas. A data de lanêÂ§amento e a versêÂ£o do contexto nêÂ£o foram confirmadas nas pêÂ¡ginas consultadas.
2. Escolha desktop ou servidor e leia o checklist correspondente.
3. Para servidor, siga [VPS.md](VPS.md). O [script SSH](ferramentas/nod_vps.sh) confere requisitos remotos e instala com acesso privado por têÂºnel.
4. Use `bash ferramentas/nod_vps.sh instalar usuario@host --chave ~/.ssh/sua_chave`. Depois abra o têÂºnel com `tunel` e consulte o token com `token`, no seu terminal. FaêÂ§a o onboarding com sua conta.
5. Revise privacidade, modelo, permissêÂµes e limite de gasto no checklist de seguranêÂ§a.
6. Escolha um pedido de TAREFAS.md, substitua os campos e confira o resultado em Usage.
7. SêÂ³ depois amplie as conexêÂµes, revise memêÂ³ria e configure rotinas; mantenha backup no servidor.

Os passos de produto remetem a FATOS.md, F03ê¢â¬âF18, F24ê¢â¬âF35 e F44ê¢â¬âF64. O onboarding, os modelos e as conexêÂµes sêÂ£o etapas para vocêÂª executar com sua conta.

## Conferir as ferramentas

```bash
bash ferramentas/test_checar_servidor.sh
bash ferramentas/test_nod_vps.sh
bash ferramentas/checar_servidor.sh
```

O verificador êÂ© sêÂ³ leitura e nêÂ£o executa Docker, instala pacotes, usa sudo ou acessa rede. Confere o disco do diretêÂ³rio atual. Usa GB decimais para comparar os valores da doc: 8 GB = 8.000.000.000 bytes e 50 GB = 50.000.000.000 bytes. Essa conversêÂ£o êÂ© uma convenêÂ§êÂ£o do kit; a doc nêÂ£o especifica GB versus GiB.

Docker e Compose sêÂ£o conferidos por metadados de pacotes instalados (dpkg ou RPM) e presenêÂ§a do comando Docker. InstalaêÂ§êÂµes manuais ou Docker Desktop podem exigir conferêÂªncia separada: versêÂ£o nêÂ£o confirmada gera FALTA. O requisito êÂ© Compose v2 ou mais novo: o plugin usado por `docker compose`, com versêÂ£o principal ê¢â°Â¥ 2 (por exemplo, 5.2.0). Compose 1.29 gera FALTA. O script nêÂ£o valida o daemon, modo Linux, permissêÂµes de uso ou a versêÂ£o efetivamente carregada por um plugin manual. PRONTO êÂ© sêÂ³ resultado das verificaêÂ§êÂµes implementadas, nêÂ£o validaêÂ§êÂ£o operacional do Nod.

Para simular sem ler a mêÂ¡quina, use `CHECAR_FAKE=1` e as variêÂ¡veis `CHECAR_FAKE_ARCH`, `CHECAR_FAKE_CORES`, `CHECAR_FAKE_MEM_BYTES`, `CHECAR_FAKE_DISK_BYTES`, `CHECAR_FAKE_DOCKER_VERSION`, `CHECAR_FAKE_COMPOSE_VERSION`, `CHECAR_FAKE_OPENSSL` e `CHECAR_FAKE_HASH`. Os dois êÂºltimos aceitam `1` (presente) ou `0` (ausente). O teste mostra exemplos. SaêÂ­da: OK/FALTA por item; resumo PRONTO com cêÂ³digo 0 ou FALTA com cêÂ³digo 1.

Fontes oficiais: [Nod](https://nod.n8n.io), [documentaêÂ§êÂ£o](https://nod.n8n.io/docs/) e [cêÂ³digo oficial](https://github.com/n8n-io/nod). O cêÂ³digo do Nod nêÂ£o faz parte deste repo.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>