<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/archify-lockup-dark.svg" />
    <img src="docs/assets/archify-lockup-light.svg" alt="Archify" width="440" height="121" />
  </picture>
</p>
<h3 align="center">Transforme tudo o que você quer entender, planejar ou compartilhar em um visual interativo.</h3>

<p align="center"><img src="docs/assets/archify-readme-hero.png" alt="Archify — diagramas interativos" width="960" /></p>

<p align="center">Descreva uma ideia, uma pergunta ou um plano ao seu agente de IA e o Archify cria um HTML interativo que você pode explorar, ajustar e compartilhar. De roteiros de viagem e mapas de estudo a sistemas complexos: faça do seu jeito.</p>

<p align="center"><strong>10 tipos de diagrama · Respostas de uma página em 4 estilos · Diagnóstico de arquitetura · Story com vídeo em 1080p · Walkthroughs de PR/MR</strong></p>

<p align="center">
  <a href="https://tt-a1i.github.io/archify/gallery.html"><strong>Demos ao vivo</strong></a> &nbsp;·&nbsp;
  <a href="#start"><strong>Começar</strong></a> &nbsp;·&nbsp;
  <a href="https://tt-a1i.github.io/archify/guide.html"><strong>Guia de cenários</strong></a> &nbsp;·&nbsp;
  <a href="#community"><strong>Comunidade</strong></a> &nbsp;·&nbsp;
  <a href="./README.md"><strong>English</strong></a> &nbsp;·&nbsp;
  <a href="./README_ZH.md"><strong>简体中文</strong></a> &nbsp;·&nbsp;
  <a href="./README_JA.md"><strong>日本語</strong></a> &nbsp;·&nbsp;
  <a href="./README_KO.md"><strong>한국어</strong></a>
</p>

<p align="center">
  <a href="https://github.com/tt-a1i/archify/stargazers"><img src="https://img.shields.io/github/stars/tt-a1i/archify?style=flat-square&amp;color=E5B650&amp;logo=github&amp;label=Stars" alt="GitHub stars" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-22c55e?style=flat-square" alt="Apache License 2.0" /></a>
  <a href="archify/SKILL.md"><img src="https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square" alt="Agent Skill" /></a>
  <a href="#apoiar-o-archify"><img src="https://img.shields.io/badge/Support-E2500E?style=flat-square" alt="Support Archify" /></a>
</p>

## Veja o Archify em ação

<!-- archify-launch-video -->

https://github.com/user-attachments/assets/6a0d6637-e3af-43af-a733-4b4b53da0542

**Uma frase. Seu repositório, mapeado.** [Veja os exemplos interativos ↗](https://tt-a1i.github.io/archify/gallery.html)

<a id="start"></a>

### Instale e depois descreva sua ideia

Funciona com Cursor, Claude Code, Codex CLI e OpenCode.

**Com um agente de IA.** Cole isto:

```text
Install Archify for me by reading https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt
```

Depois envie ao seu agente:

```text
Use o Archify para diagramar uma requisição web: o navegador chama a API,
a API consulta o Redis e, em caso de cache miss, consulta o PostgreSQL e preenche o cache.
```

Em seguida, continue: “Adicione autenticação”, “Destaque o caminho do cache miss” ou “Mude para o tema claro”. Você pode começar só com uma descrição ou pedir ao agente que leia um repositório quando precisar de um diagrama com base no código.

```text
Analise este repositório e use o Archify para criar um diagrama de arquitetura de runtime em alto nível.
Mostre de 8 a 12 componentes principais, os caminhos principais, as dependências externas e os limites de confiança.
Em vez de adicionar mais conexões, coloque os detalhes secundários nos cartões.
```

[Escolha seu agente](https://tt-a1i.github.io/archify/start.html?agent=cursor&type=architecture) · [Detalhes de instalação e verificação de atualizações](#início-rápido)

## Faça uma pergunta e receba uma resposta de uma página

Nem toda resposta cabe em um único diagrama. Peça ao seu agente que responda em formato de página e o Archify cria um **explainer**: a conclusão vem primeiro, depois um painel por pergunta, com tabelas, passos, gráficos, código e diagramas validados.

[![Um explainer: a resposta primeiro e, ao lado, os passos junto do diagrama de sequência que eles percorrem](docs/assets/explainer-tls-en.png)](https://archify.si/cases/explainer/tls-first-visit.html)

- **Conclusão primeiro.** A resposta e seus motivos vêm na frente; cada painel responde a uma pergunta.
- **Texto e imagem explicam juntos.** Os passos ficam ao lado do diagrama que percorrem e destacam as partes conforme você lê. Clique em qualquer nó para abrir a visualização interativa completa.
- **Fácil de conferir.** As afirmações citam fontes numeradas; trechos do repositório ficam fixados em um commit e abrem em um cartão de código-fonte.
- **Fácil de compartilhar.** Um único arquivo HTML com quatro estilos e temas claro e escuro. Exporte uma imagem longa em PNG, WebP ou JPG, ou imprima em PDF. Pergunte sobre qualquer painel para gerar um acompanhamento que seu agente usa para revisar apenas aquele painel.

```text
Use o Archify para responder em uma página: o P99 da nossa API foi de 80 ms para 600 ms
enquanto a média quase não mudou. Qual é a causa provável e como devemos investigar?
```

No modo padrão `offer`, o agente responde primeiro no chat e pode sugerir um Explainer, no máximo uma vez por conversa, para um fluxo complexo, um diagnóstico, uma comparação ou um relatório. Peça um Explainer ou uma página para criá-lo diretamente.

Para mudar o padrão, avise o agente ou adicione uma linha ao arquivo de regras globais dele (como `~/.codex/AGENTS.md` ou `~/.claude/CLAUDE.md`). `[archify explainer: on-demand]` desliga as sugestões e só cria páginas quando você pede. `[archify explainer: proactive]` cria páginas automaticamente para respostas complexas elegíveis, e `[archify explainer: always-on]` anexa uma página compacta a cada resposta elegível que chega a uma conclusão. Remova a linha para voltar ao `offer`.

Exemplos ao vivo: [Primeira visita HTTPS (inglês)](https://archify.si/cases/explainer/tls-first-visit.html) · [Latência P99 (chinês)](https://archify.si/cases/explainer/p99-tail-latency.html) · [Como o finalize do Archify mantém o último arquivo bom, lido deste repositório (chinês)](https://archify.si/cases/explainer/finalize-delivery.html) · [Checklist do primeiro aluguel (chinês)](https://archify.si/cases/explainer/first-rental.html)

## O que ele consegue mostrar?

| Explicar um fluxo de agente | Rastrear um cache miss | Explorar relações entre serviços |
|---|---|---|
| [![Agent workflow tracing everything the planner drives](docs/assets/archify-demo-reach.png)](https://tt-a1i.github.io/archify/gallery/artifacts/agent-tool-call.workflow.html?theme=dark&present=1#focus=planner&reach=downstream) | [![Cache-miss sequence showing the Web App to Postgres route](docs/assets/archify-demo-route.png)](https://tt-a1i.github.io/archify/gallery/artifacts/cache-miss.sequence.html?theme=dark&present=1#route=web~db) | [![Production architecture comparing backend and database roles](docs/assets/archify-demo-lens.png)](https://tt-a1i.github.io/archify/gallery/artifacts/production-deployment.architecture.html?theme=dark&present=1#lens=backend~database) |
| Siga tudo o que vem depois de uma etapa. | Destaque o caminho do app web até o banco de dados. | Concentre-se nas conexões declaradas entre back-end e banco de dados. |

O [Proof Lab](https://tt-a1i.github.io/archify/gallery.html) reúne os cenários incluídos no repositório, as fontes JSON e os resultados da validação.

### Diagnostique um repositório

<sub>CODE ANALYSIS · integrado à Skill, sem instalação extra</sub>

| Mapa estelar de dependências | Modelo 3D da mesma análise |
|---|---|
| [![Mapa estelar Atlas: módulos dispostos em um círculo, dependências de arquivos cruzando o interior e um painel lateral com achados e acoplamento](docs/assets/code-analysis-views/atlas.png)](archify/modules/code-analysis/docs/USAGE.md) | [![Atlas 3D: o módulo mais dependido vira o tronco e os demais se ramificam na altura da sua camada de dependência](docs/assets/code-analysis-views/atlas-3d.png)](archify/modules/code-analysis/docs/USAGE.md) |

O **Diagnóstico de arquitetura** lê o repositório e mostra como o código realmente se conecta: dependências cíclicas, módulos excessivamente acoplados, pontos críticos de complexidade e violações de regras de camadas, com links para o código-fonte que sustenta cada achado e tarefas de correção que você pode entregar diretamente ao agente. Combinado a um diagrama de arquitetura, mostra a contagem de problemas em cada componente. Suporta JS/TS, Python, Java, Go, Rust, C e C++, e o resultado é um único arquivo HTML que abre offline.

```text
Use archify Code Analysis on this repository: show module coupling, dependency cycles and hotspots.
```

[Guia do Code Analysis](archify/modules/code-analysis/docs/USAGE.md)

### Explique com uma Story ou um PR

<sub>STORY · WALKTHROUGH DE PR</sub>

- **Vídeo Story.** Peça ao agente e qualquer diagrama ganha uma história guiada. A página passa a ter um modo Story com linha do tempo e legendas, e **Export → Story video** gera um vídeo em 1080p a 60 fps (WebM ou MP4). Vários diagramas também podem ser combinados em uma página de palco ou em um único vídeo. [Guia de criação de Story](archify/references/story-authoring.md)
- **Walkthrough de PR.** Peça ao agente que explique um PR ou um branch e o Archify marca as mudanças diretamente no diagrama, com versões clara e escura que podem ser anexadas a um PR do GitHub ou a um MR do GitLab. A Skill `archify-pr`, incluída na instalação padrão, só sugere um diagrama ao preparar um PR quando há uma alteração substancial. [Revisão de PR](archify/references/pr-review.md)

```text
Use archify to add a guided story to this diagram and export it as a video.
```

## Início rápido

**Versão estável atual:** `v3.3.5`. Consulte o [histórico de mudanças](CHANGELOG.md#335--2026-12-06).

### 1. Instalar

**Deixe seu agente de IA fazer isso**

Cole esta frase:

```text
Install Archify for me by reading https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt
```

Você também pode instalar sem confirmações. Use `--agent` uma vez ou repita-o para cada destino (`cursor`, `codex`, `claude-code`, `opencode`, `github-copilot`, `devin`). `--copy` copia os arquivos em vez de criar links simbólicos.

Instalar apenas no Cursor:

```bash
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent cursor --global --copy --yes
```

Ou, se você precisar dos seis agentes:

```bash
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent cursor --agent codex --agent claude-code --agent opencode --agent github-copilot --agent devin --global --copy --yes
```

A instalação padrão inclui a companheira `archify-pr`. Ela fica em silêncio em mudanças pequenas, como documentação, arquivos de lock e formatação, e só sugere um diagrama ao preparar um PR com um diff substancial. Adicione `[archify pr: on-demand]` ao arquivo de regras globais do agente para desligar as sugestões. Para manter só o `/archify`, remova a companheira com `npx -y skills@latest remove archify-pr --agent cursor --global --yes` (omita `--global` em instalações só do projeto). Se você já tem apenas o `/archify`, adicione a companheira com `npx -y skills@latest add https://archify.si --skill archify-pr --agent cursor --global --copy --yes`.

<details>
<summary>Outras formas de instalar e como funciona a verificação de atualizações</summary>

Experimente sem instalar:

```bash
npx skills use tt-a1i/archify@archify --agent codex
```

O Archify pode fazer um GET no manifesto estável fixo para exibir um lembrete opcional de atualização, mas nunca baixa nem instala atualizações. Defina `ARCHIFY_UPDATE_CHECK_DISABLED=1` para desligar tanto a requisição de rede quanto o armazenamento do estado do lembrete. Uma verificação lenta termina em segundo plano e pode exibir o lembrete na próxima entrega. Quando uma atualização é confirmada, o aviso dispensável aparece na barra superior de diagramas largos com espaço suficiente e, nos demais, no rodapé. O aviso funciona offline e não faz requisições de rede. Ele tem um botão que copia de uma vez o prompt de atualização para o agente e um link para as notas de versão. Passe `--no-update-notice` ou defina `ARCHIFY_UPDATE_NOTICE_DISABLED=1` e a página não muda.

</details>

### 2. Comece com uma descrição — não é preciso um repositório

```text
Use o Archify para desenhar: Browser -> API -> Redis cache -> PostgreSQL fallback.
```

O **Diagnóstico de arquitetura**, integrado ao Archify, mostra as dependências do repositório em um mapa estelar radial e em um modelo 3D giratório. Ele exibe a contagem de achados em cada componente de um diagrama de arquitetura existente e, ao selecionar uma dependência cíclica ou uma dependência ausente do diagrama, você vê o código-fonte relacionado. Quando você entrega um diagrama de arquitetura criado a partir de um repositório, o Archify indica no fim do resumo o que o diagnóstico pode fazer, e o diagrama também mostra um botão no canto superior direito que abre a explicação. O diagnóstico só começa com o seu consentimento. Não há nada extra para instalar. Veja detalhes no [guia de uso do Code Analysis](archify/modules/code-analysis/docs/USAGE.md).

```text
Use archify Code Analysis on this repository: show module coupling, dependency cycles and hotspots.
```

### 3. Refine conversando

Continue com pedidos concretos, como `adicione Redis`, `mova a autenticação para a esquerda` ou `destaque o caminho de rollback`. O Archify mantém o typed source para fazer edições seletivas.

## Experimente no DeepSeek Harness

<p align="center"><a href="integrations/deepseek-harness/README.md"><img src="docs/assets/archify-dsh-lockup.svg" alt="Archify × DSH" width="440" /></a></p>

O Archify também funciona no [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH) por meio do plugin da comunidade **`@tt-a1i/archify-dsh`**. A versão 1.2.0 inclui a Skill do Archify 3.3.0, então um único comando habilita diagramas, respostas de uma página e análise de código nas sessões do dsh.

```bash
dsh plugin --profile web add @tt-a1i/archify-dsh@1.2.0
```

Depois peça: `Use the archify skill to map this repository's runtime architecture.`

<sub>Integração da comunidade para o preview de desenvolvedor `@deepseek-ai/dsh@0.2.2-rc.5`, Node `^22.19.0 || >=24.0.0`. Não é um produto oficial da DeepSeek. Para compatibilidade, atualização e remoção, veja o [guia de instalação](integrations/deepseek-harness/README.md).</sub>

## Escolha o diagrama certo

| Tipo | Quando usar | O que incluir no pedido |
|---|---|---|
| **Architecture** | Componentes, serviços, armazenamentos, limites | Escopo, componentes principais, caminhos principais |
| **Workflow** | CI/CD, aprovações, chamadas de ferramenta, procedimentos operacionais | Participantes, ordem, ramificações, exceções |
| **Sequence** | Chamadas de API, fallback de cache, autenticação, rastreamento assíncrono | Quem chama, quem recebe, respostas, tempo |
| **Data Flow** | Pipelines, linhagem, PII, consumidores | Fontes, transformações, armazenamentos, limites |
| **Lifecycle** | Estados, tentativas, espera, resultados finais | Estados, eventos, caminhos de nova tentativa e cancelamento |
| **ERD** | Esquema de banco de dados: tabelas, colunas, chaves, cardinalidade | Tabelas, todas as colunas com tipos, chaves primárias/estrangeiras/únicas, cardinalidade das relações |
| **Class** | Classes, interfaces, membros principais, relações entre tipos | Tipos, membros principais, herança e implementação de interfaces, composição e dependências |
| **Tree** | Hierarquias de pai único: repositórios, módulos, decomposição de funcionalidades | Raiz, níveis, o que contém cada ramo |
| **Timeline** | Revisões de incidentes e histórico de releases, quando e em que ordem ocorreu | Momentos com fuso horário, eventos, raias por fonte, se o tempo é observado ou ilustrativo |
| **Waterfall** | Onde o tempo foi gasto em uma requisição ou execução de agente | Spans, início e duração, aninhamento, se as durações são medidas ou ilustrativas |

Se você não sabe qual tipo usar, veja o [guia interativo de cenários](https://tt-a1i.github.io/archify/guide.html) ou pergunte à CLI:

```bash
node archify/bin/archify.mjs guide "Show an API request with Redis cache miss"
node archify/bin/archify.mjs guide "Mostre tópicos Kafka, grupos de consumidores, reprocessamento e DLQ" --json
```

## Por que o Archify

| Entender a estrutura | Seguir o fluxo |
|---|---|
| Mapeie componentes, workflows e relações a partir do código ou de uma descrição. | Explore nós, siga caminhos e compartilhe a visualização atual por link. |
| **Estenda do seu jeito** | **Compartilhe o resultado** |
| Mantenha o código-fonte editável e acrescente recursos ao código aberto ou ao HTML gerado. | Compartilhe o HTML independente ou exporte imagens, vídeos e cartões de compartilhamento. |

- Cada modo baseado em renderizador tem um typed JSON IR reproduzível.
- Esquema, layout, HTML/SVG, caminhos e folga de rótulos precisam passar antes de o resultado ser substituído.
- `validate --json` e `deliver --json` retornam o código da regra, o alvo, a evidência medida e as correções compatíveis.
- O resultado é, por padrão, um único arquivo HTML.

## Como funciona

| Etapa | O que acontece |
|---|---|
| **Generate** | O agente cria o typed JSON IR a partir da descrição. |
| **Validate** | O validador integrado e as regras de layout inspecionam a fonte e, em caso de falha, indicam em JSON legível por máquina exatamente o que corrigir. |
| **Preview** | Opcionalmente, observa uma fonte e recarrega apenas as revisões validadas. |
| **Deliver** | Renderiza, verifica e só substitui o arquivo de destino quando o resultado passa. |
| **Iterate** | O agente atualiza o source mantendo estável a estrutura que não mudou. |

```bash
cd archify
node bin/archify.mjs doctor
node bin/archify.mjs demo /tmp/archify-demo
node bin/archify.mjs guide "Mostre verificações de CI/CD, aprovação, deploy e rollback"
node bin/archify.mjs validate workflow examples/agent-tool-call.workflow.json --quality showcase --json
```

## Explorar e compartilhar o resultado

| Ação | Controle |
|---|---|
| Abrir o guia do diagrama | `?` |
| Encontrar um nó e focar nele | `/` |
| Rastrear relações declaradas a montante/a jusante | Foco no nó → `Upstream` / `Downstream` |
| Explorar um caminho direcionado | `R` ou `PATH` |
| Comparar um ou dois papéis | `L` ou `LENS` |
| Abrir o mapa geral | `M` ou `MAP` |
| Modo de apresentação | `F` |
| Reproduzir a story guiada ou exportar o vídeo (diagramas com story) | Controles de movimento → `Story` · Export → `Story video` |
| Estilo visual, tema, exportação | `S` / `T` / `E` |
| Ampliar, reduzir e redefinir | `+` / `-` / `0` |

Links estáveis restauram os estados `#focus=<id>`, `#focus=<id>&reach=upstream|downstream`, `#relation=<id>`, `#route=<source>~<target>` e `#lens=<kind>~<kind>`.

## Opções de instalação

| Ambiente | Onde instalar ou como | O que oferece |
|---|---|---|
| Claude Code | `~/.claude/skills/` ou `.claude/skills/` | Renderizadores completos e fluxo de validação |
| Codex CLI | `~/.agents/skills/` ou `.agents/skills/` | Renderizadores completos e fluxo de validação |
| OpenCode | `~/.config/opencode/skills/`, `.opencode/skills/`, `.agents/skills/` | Renderizadores completos e fluxo de validação |
| Claude.ai | Envie `archify.zip` em Settings → Capabilities → Skills | Depende de o sandbox ter acesso ao Node.js |

## Referências e escopo

- [Referência de esquemas](archify/schemas/README.md) · [Contrato da Skill e dos renderizadores](archify/SKILL.md) · [Exemplos](archify/examples/) · [Guia de criação para agentes](docs/authoring-cookbook.md)
- [Histórico de mudanças](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Proof Lab gerado](https://tt-a1i.github.io/archify/gallery.html)

Análise automática de Mermaid, compartilhamento hospedado e editor WYSIWYG estão fora do escopo atual. Diagramas de arquitetura podem ativar o posicionamento automático com `layout.mode: "auto"`. Os demais diagramas seguem as regras de layout de cada renderizador; por exemplo, o diagrama em árvore calcula as posições dos nós a partir das relações pai-filho que você definiu.

<a id="community"></a>

## Comunidade

Converse com outros usuários e desenvolvedores, compartilhe ideias e pedidos de funcionalidades, relate bugs e ajude a melhorar o Archify.

- [Discord](https://discord.gg/6xWMjgCeUq)
- WeChat: o código QR pode expirar periodicamente; nesse caso, peça o mais recente no Discord ou no QQ.
- Grupo do QQ: `1121948602`

## Licença

[Apache-2.0](LICENSE) — você pode usar, modificar e distribuir livremente.

A permissão MIT original continua válida. Veja [NOTICE](NOTICE) e [LICENSE-MIT](LICENSE-MIT). Componentes de terceiros mantêm suas próprias licenças. A licença do software não altera a propriedade do conteúdo que você cria nem concede direitos gerais de uso da marca Archify.

## Contribuir

Issues, Pull Requests e diagramas de casos de uso reais são bem-vindos. Comece pelo [guia de contribuição](CONTRIBUTING.md). Relate falhas com o formulário de bug reproduzível e envie diagramas validados pelo [formulário de Showcase da comunidade](https://github.com/tt-a1i/archify/issues/new?template=showcase.yml).

## Apoiar o Archify

Se o Archify foi útil, você pode apoiar o desenvolvimento contínuo. Obrigado por ajudar o projeto a continuar ❤️

<details>
<summary>Apoiar com WeChat Pay</summary>

Escaneie o código QR abaixo com o WeChat ou salve a imagem e reconheça-a no WeChat.

<p align="center"><img src="docs/assets/support/wechat-pay.png" alt="Código QR do WeChat Pay para apoiar o mantenedor do Archify" width="240" /></p>

</details>

<details>
<summary>Apoiar com Alipay</summary>

Escaneie o código QR abaixo com o Alipay ou salve a imagem e reconheça-a no Alipay.

<p align="center"><img src="docs/assets/support/alipay.png" alt="Código QR do Alipay para apoiar o mantenedor do Archify (o nome está oculto)" width="240" /></p>

</details>

Usar, compartilhar, relatar bugs e contribuir com melhorias também ajuda o projeto.

## Contribuidores

Agradecemos a todos que ajudaram a construir o Archify. [Conheça todos.](https://github.com/tt-a1i/archify/graphs/contributors) ❤️

<p align="center"><a href="https://github.com/tt-a1i/archify/graphs/contributors"><img alt="Contribuidores do Archify" src="https://raw.githubusercontent.com/tt-a1i/archify/contributors/contributors.svg" width="1000" /></a></p>

## Star History

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tt-a1i/archify/star-history/assets/star-history-dark.svg" /><img alt="Star History" src="https://raw.githubusercontent.com/tt-a1i/archify/star-history/assets/star-history-light.svg" /></picture></p>
