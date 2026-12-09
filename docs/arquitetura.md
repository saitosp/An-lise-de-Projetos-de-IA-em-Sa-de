# Arquitetura

## Visão geral

O app tem duas versões:

- **Versão pública (estática):** página web que roda no navegador do visitante. Busca as bases de evidência direto do navegador, sem salvar projetos.
- **Versão completa (no Muse):** app com servidor, que salva os projetos, atualiza o Radar de Oportunidades semanalmente e busca as bases no servidor.

## Fluxo de análise

1. O pesquisador descreve um problema real, escolhe o contexto de uso e informa os dados que já tem.
2. Os termos do problema, em português, são convertidos para inglês técnico.
3. A análise consulta Europe PMC, PubMed e ClinicalTrials.gov, com OpenAlex, Semantic Scholar e Crossref como fontes alternativas.
4. A ficha é gerada com veredito, escores de evidência, maturidade, impacto e viabilidade, prontidão separada para pesquisa e uso clínico, dados necessários, riscos, notas regulatórias e próximos passos.
5. Cada referência indica sua fonte. Se uma fonte falhar, a ficha avisa qual foi.

## Ordenação de referências

A cada nova pesquisa o pesquisador escolhe: Relevância (padrão), Fator de impacto, Mais recentes, Mais citadas ou Tipo de estudo. O fator de impacto usa o OpenAlex como proxy aberto; sem métrica, a referência aparece como “sem FI disponível”.

## Explorar por área

Sem descrever um problema, o pesquisador escolhe uma área e recebe de 4 a 6 frentes promissoras, com problema, por que agora, nível de evidência, escore de oportunidade e evidências. O botão “Transformar em projeto” leva a frente para o formulário de análise.

## Limitações conhecidas

- A versão pública depende da rede do navegador do visitante: se todas as bases forem bloqueadas, temas sem captura não geram ficha ao vivo.
- Temas frequentes têm evidências capturadas em 08/12/2026 como reserva, com aviso de captura datada.
- Os escores são uma leitura transparente da literatura, não uma revisão sistemática.
