# Changelog

Todas as mudanças relevantes deste projeto serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o projeto não possui versionamento semântico definido até o momento.

## [Não lançado]

### Adicionado

- Ícone SVG padrão em `assets/icon.svg`, carregado pelo `index.html`.
- Base cumulativa local de sugestão por `Host + Problem/Trigger → Área responsável`, incluindo metadados ocultos nos exports CSV/HTML.
- Importação e restauração da base de aprendizado a partir dos arquivos exportados.
- Persistência dos dois últimos arquivos processados no IndexedDB, com restauração automática ao abrir a página.
- Timestamp UTC ISO 8601 nos metadados dos arquivos exportados.
- Confirmação vermelha antes de importar um levantamento anterior mais antigo que o levantamento atual.
- Suporte à importação de CSV ou HTML exportado pelo analisador.
- Documentação ampliada no `README.md`, incluindo:
  - funcionalidades da aplicação;
  - fluxo de uso;
  - formatos e aliases de CSV reconhecidos;
  - regras de classificação por data;
  - severidades suportadas;
  - processo de comparação de levantamentos;
  - exportações disponíveis;
  - armazenamento local;
  - temas;
  - testes rápidos;
  - solução de problemas e limitações conhecidas.
- Arquivo `CHANGELOG.md` para acompanhar futuras alterações do projeto.
- Ordenação clicável em todas as colunas da tabela operacional do tópico 4.
- Indicadores visuais de coluna e direção da ordenação ativa.

### Alterado

- Os nomes dos exports CSV e HTML permanecem fixos para facilitar substituição recorrente.
- A data/hora UTC fica nos metadados internos dos exports, e não no nome dos arquivos.
- Chamados e observações não são incluídos na base de aprendizado por Host + Trigger.
- O botão "Limpar arquivos" também remove os arquivos persistidos no IndexedDB.
- Documentação atualizada para esclarecer que a aplicação é publicada online no GitHub, enquanto CSVs e dados operacionais são processados e mantidos no navegador.
- Esclarecimento técnico de que os dados persistentes são armazenados no `localStorage` da origem publicada e não devem ser confundidos com o cache HTTP do navegador.
- Datas são ordenadas pela data real, severidades pelo nível Zabbix e classificação pela faixa lógica da idade.

## [2026-12-28]

### Adicionado

- Documentação inicial mais completa da versão atual do Analisador Zabbix.

### Observado na versão atual

- Página única em `index.html` com processamento local de CSV.
- Importação de levantamento atual e levantamento anterior opcional.
- Indicadores, gráficos, filtros e tabela operacional.
- Comparação por ID de evento ou pela chave fallback de host, problema e data.
- Salvamento local de anotações, largura das colunas e tema.
- Exportação em CSV, HTML e TXT.
- Temas Vanilla, Escuro e Voke.
