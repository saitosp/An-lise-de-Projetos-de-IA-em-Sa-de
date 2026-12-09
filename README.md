# Análise de Projetos de IA em Saúde

App web para analisar projetos promissores de inteligência artificial para problemas reais em medicina e saúde, sempre com base em evidências científicas atualizadas e confiáveis.

Versão pública para abrir no navegador e compartilhar:

https://muse.ai/s/analise-de-projetos-de-ia-em-saude-web-xjxh6xj5xwxgx0xgxz9/xq8LLUO9PIU2omBSVEhp8vtHk7fpDwOYLp3LbWJlm9E

## O que o app faz

- **Analisar um problema:** descreva um problema real — população, exame ou desfecho — e receba uma ficha de projeto com nível de evidência, maturidade, impacto potencial, dados necessários, riscos e próximos passos. Pesquisa e uso clínico são avaliados separadamente, sempre.
- **Explorar por área:** escolha só uma área, sem descrever um problema, e veja as frentes de IA mais promissoras nela, com evidência e escore de oportunidade. Dá para transformar uma frente em projeto e gerar a ficha completa.
- **Radar de Oportunidades:** frentes promissoras da literatura recente, atualizadas semanalmente.
- **Buscar evidências:** busca livre na literatura, com a fonte de cada referência.
- **Ordenar referências por:** Relevância (padrão), Fator de impacto, Mais recentes, Mais citadas e Tipo de estudo. A escolha é feita a cada nova pesquisa. O fator de impacto usa o OpenAlex como proxy aberto; periódicos sem métrica aparecem como “sem FI disponível”, sem valor inventado.

## Fontes de evidência

A análise consulta, em tempo real, Europe PMC, PubMed e ClinicalTrials.gov, com OpenAlex, Semantic Scholar e Crossref como fontes alternativas quando uma base falha. Cada referência indica de qual fonte veio, e a ficha avisa por fonte quando uma busca falha.

Os termos do problema, escritos em português, são convertidos automaticamente para inglês técnico antes da busca, porque essas bases indexam a literatura em inglês.

## Escopo

Amplo: medicina e saúde em geral, com destaque para medicina nuclear e PET/CT, segmentação em CT e MRI, DICOM e MONAI, e ferramentas abertas como MOOSE, autoPET e TMTV-Net.

## Aviso importante

- Só para pesquisa. Os escores são uma leitura transparente da literatura e não substituem revisão sistemática, avaliação de comitê nem decisão clínica.
- Nenhum dado de paciente é coletado pela versão pública.
- A versão pública não salva projetos. A versão completa, no Muse, salva os projetos e atualiza o Radar semanalmente.

## Licença

Conteúdo deste repositório: a definir pelo autor.
