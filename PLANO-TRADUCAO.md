# Plano de tradução — PT-BR

## Escopo

Traduzir os 14 notebooks do curso GESIS, o README e o programa de estudos. Preservar a estrutura de diretórios e os identificadores A1–D5. O arquivo de licença original deve permanecer intacto. Não atribuir autoria do curso original à edição brasileira.

## Fluxo

1. Fazer um fork do repositório original, mantendo histórico e créditos.
2. Traduzir as células Markdown e os comentários didáticos de cada notebook, preservando referências, URLs, HTML, comandos, código e nomes de arquivos.
3. Validar o JSON de cada notebook, conferir a correspondência de células, imagens, links e referências; executar as aulas em ambiente separado, quando os dados e dependências permitirem.
4. Marcar as aulas traduzidas e distingui-las das revisadas e testadas. Não apresentar a edição como completa antes de concluir a revisão.
5. Revisar fontes de dados e direitos de imagens separadamente. Não substituir bases originais por brasileiras sem indicação explícita.
6. Em uma fase posterior, acrescentar atividades opcionais com dados públicos brasileiros (IBGE/SIDRA, IPEA, TSE, DATASUS), separadas das aulas originais e com referências próprias.

## Terminologia

- Computational Social Science (CSS): Ciência Social Computacional (CSC)
- Data collection: coleta de dados
- Data preprocessing: pré-processamento de dados
- Web scraping: raspagem de dados na web
- Network analysis: análise de redes
- Machine learning: aprendizado de máquina
- Natural language processing: processamento de linguagem natural (PLN)
- Topic modeling: modelagem de tópicos
- Reproducibility: reprodutibilidade

## Progresso inicial

- [x] README em português e créditos originais
- [x] A1 — tradução preliminar das células explicativas; código preservado
- [ ] A1 — revisão técnica e execução no ambiente atual
- [ ] A2, A3: introdução
- [ ] B1, B2, B3: coleta
- [ ] C1, C2, C3: pré-processamento
- [ ] D1, D2, D3, D4, D5: análise
- [ ] Programa em PDF — tradução/revisão
- [ ] Revisar configuração Binder/Colab sem alterar o ambiente original silenciosamente

## Como aplicar o primeiro pacote

O ZIP contém apenas os arquivos novos e modificados, não o curso inteiro. Extraia **na raiz de um fork/clonagem do original**, preservando todos os demais arquivos. O arquivo LICENSE.md original não deve ser substituído. Revise os diffs e publique com sua própria conta do GitHub.
