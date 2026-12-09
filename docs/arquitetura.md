# Arquitetura

## Visão geral

O app tem duas versões, com nomes exibidos para distinguir de bate o olho:

- **Pública — Análise de Projetos de IA em Saúde (estática):** página web que roda no navegador do visitante. Busca as bases de evidência direto do navegador, sem salvar projetos. Código exportado em `app/public/index.html`.
- **Completa — Análise de Projetos de IA em Saúde (no Muse):** app com servidor, que salva os projetos, atualiza o Radar de Oportunidades semanalmente e busca as bases no servidor.

## Fluxo de análise

1. O pesquisador descreve um problema real, escolhe o contexto de uso e informa os dados que já tem. Não há campo Área no formulário de análise em nenhuma das versões.
2. Os termos do problema, em português, são convertidos para inglês técnico.
3. A análise consulta Europe PMC, PubMed e ClinicalTrials.gov, com OpenAlex, Semantic Scholar e Crossref como fontes alternativas.
4. A ficha é gerada com veredito, escores de evidência, maturidade, impacto e viabilidade, prontidão separada para pesquisa e uso clínico, dados necessários, riscos, notas regulatórias e próximos passos.
5. Cada referência indica sua fonte. Se uma fonte falhar, a ficha avisa qual foi.
6. Se a busca específica ao vivo retornar 0 artigos e 0 ensaios, a versão pública diz honestamente que não encontrou evidência específica para aquele tema e não gera ficha — sem fallback genérico para literatura genérica.

## Contexto

O Contexto é só o estágio da iniciativa, com duas opções: “Pesquisa / estudo piloto” e “Apoio à decisão (uso clínico futuro)”. “Triagem / priorização de fila” e “Gestão e eficiência operacional” foram removidas em 09/12/2026 porque não são estágios e distorciam a leitura de maturidade; o tipo de problema já vem da descrição do problema.

## Ordenação de referências

A cada nova pesquisa o pesquisador escolhe: Relevância (padrão), Fator de impacto, Mais recentes, Mais citadas ou Tipo de estudo. O fator de impacto usa o OpenAlex como proxy aberto; sem métrica, a referência aparece como “sem FI disponível”. Na versão pública o seletor fica sempre visível no formulário, acima do botão de analisar, com o topo compactado para aparecer na primeira tela no desktop e no celular.

## Ensaios

Os ensaios do ClinicalTrials.gov passam por filtro de relevância ao problema. Quando nenhum ensaio é diretamente sobre o tema, a ficha diz isso, em vez de listar ensaios alheios.

## Explorar por área

Sem descrever um problema, o pesquisador escolhe uma área e recebe de 4 a 6 frentes promissoras, com problema, por que agora, nível de evidência, escore de oportunidade e evidências. O botão “Transformar em projeto” leva a frente para o formulário de análise. Só na versão completa.

## Radar

Na versão completa, “Atualizar radar” distingue atualização real, “bases responderam mas sem artigos recentes” e “nenhuma base respondeu”, com o erro por fonte, e mostra a mensagem no cliente.

## Limitações conhecidas

- A versão pública depende da rede do navegador do visitante: se todas as bases forem bloqueadas, temas sem captura não geram ficha ao vivo.
- Temas frequentes têm evidências capturadas em 08/12/2026 como reserva, com aviso de captura datada — só quando nenhuma base responde ao vivo.
- Os escores são uma leitura transparente da literatura, não uma revisão sistemática.
