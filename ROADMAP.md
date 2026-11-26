# freeai — Roadmap
> Pending work only. Completed items are deleted -- git is the history. A rejected idea gets one
> line under `## Rejected` so it does not resurface looking new.

## Status

v0.1.0 shipped. Rotina: revisão mensal de limites.

## Backlog

- [ ] [colibri-streaming] Alta prioridade: avaliar JustVugg/colibri antes de recomendar instalação; fixar versão/modelo, RAM/disco, latência inicial e tokens/s numa configuração útil. Sem baixar pesos nesta triagem. Ref: refs/REFS.md [Colibri].

- [ ] [glm52-comparison] Comparar GLM-5.2 em tarefas e programa de execução equivalentes; separar qualidade do modelo, ferramentas, custo remoto e memória persistente. Reusar [colibri-streaming] para viabilidade local. Ref: refs/REFS.md [GLM-5.2].

- [ ] [jcode] Identificar fonte e licença do JCode; comparar tarefa real, memória e desempenho. Separar programa gratuito do custo do modelo; não adotar memória automática por causa do post. Ref: refs/REFS.md [JCode].

- [ ] [qwen-modified] Avaliar a variante Qwen modificada para uma tarefa local concreta; conferir origem, licença, hardware e qualidade contra o original antes de recomendar. Ref: refs/REFS.md [Qwen modified].

- [ ] [nomad] Avaliar se o pacote local opcional de IA do NOMAD acrescenta algo às opções de programação já mapeadas, distinguindo biblioteca offline, requisitos e instalação do modelo. Ref: refs/REFS.md [nomad].

- [ ] [r-cli] Comparar qualidade, tokens, custo total e dependência de serviços em uma tarefa equivalente antes de incluir o R-CLI como alternativa gratuita. Ref: refs/REFS.md [r-cli].

- [ ] [model-continuity] Avaliar continuidade e licença das fontes dos modelos realmente usados; um repositório desativado não prova banimento geral nem justifica baixar o derivado citado. Ref: refs/REFS.md [model-continuity].

- [ ] [airllm] Avaliar streaming como troca entre capacidade e latência, mantendo hardware medido, armazenamento em terabytes e tempo por token antes de recomendar instalação. Ref: refs/REFS.md [airllm]. Incluir a captura Kimi-em-C DcjlgleALHo; verificar implementação e segundos/token antes de baixar.

- [ ] [deepinfer] Registrar DeepInfer como referência provável de infraestrutura para datacenter, com identificação ainda inferida; não apresentá-lo como opção para notebook. Ref: refs/REFS.md [deepinfer].

- [ ] [unsloth-browser] Avaliar requisitos e limites documentados do agente de navegador antes de incluí-lo como opção local; registrar restrições de rede, confirmação e memória. Ref: refs/REFS.md [unsloth-browser].

- [ ] [rated-tools] Confrontar as opiniões do carrossel com fontes oficiais das camadas gratuitas de ferramentas para programação; separar popularidade, utilidade e custo real. Ref: refs/REFS.md [rated-tools].

- [ ] [mesh-llm] Avaliar custo, disponibilidade de nós confiáveis e compatibilidade de modelos antes de incluir inferência distribuída como opção gratuita; nós remotos não são memória local. Ref: refs/REFS.md [mesh-llm].

- [ ] [strata-local] Avaliar os limites documentados de memória, armazenamento, contexto e omissão de especialistas antes de incluir Strata como opção local; não anunciar viabilidade em notebook de 6 GB. Ref: refs/REFS.md [strata-local].

- [ ] [unsloth-local-models] Catalogar no FreeAI: Unsloth Studio (fine-tuning gratuito no Colab sem código) e viabilidade local de GLM 5.3 Flash X e Ternary Bonsai 2 para hardware acessível. Comparar Bonsai 2 9B e 27B na mesma tarefa de programação em uma placa de 6 GB. Medir pico de memória e velocidade com o mesmo contexto. Ver refs/REFS.md [unsloth-local-models] e [bonsai-2].

- [ ] [hob-desktop] Avaliar Hob como assistente desktop local: memória e processamento reais, qualidade em português, trabalho com arquivos e operação sem rede após baixar os modelos; decidir inclusão no FreeAI. Ref: refs/REFS.md [hob-desktop].


- [ ] Revisão mensal dos limites: bater o carimbo "verificado em" de cada tabela contra a página oficial
- [ ] Rastrear o catálogo `:free` do OpenRouter — modelos entram e saem toda semana, a tabela de modelos envelhece rápido
- [ ] Coluna "degrau pago" nos provedores — o preço do primeiro plano depois da camada gratuita
- [ ] Ficha padrão por setup, igual em toda tabela: passo a passo de instalação, quanto e como se usa, precisão/qualidade
      observada, fonte oficial, data da observação — e um ranking por recomendação no topo (INBOX 2026-08-27)
- [ ] Re-checar "ainda é grátis?" a cada commit, não só no ciclo mensal — o carimbo vira mentira entre uma revisão e outra
- [ ] Espelho en-us das tabelas, com o pt-BR continuando canônico
- [ ] Candidatos a avaliar, todos conferidos na página oficial antes de entrar: **Kimi K3** (50M tokens grátis via
      TokenRouter, chave OpenAI-compatível — alegação de post de Instagram, @godofprompt, INBOX 2026-08-24), **GLM 5.3**
      e **ox alpha via opencode** (Lucas, mesma entrada)

## Rejected

- Copiar limites de blogs agregadores sem link oficial: número da camada gratuita sem fonte é ruído um mês depois.
