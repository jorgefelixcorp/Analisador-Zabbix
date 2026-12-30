# Analisador Zabbix

O **Analisador Zabbix** é uma página HTML única para analisar alertas ativos exportados do Zabbix, preparar o acompanhamento semanal de L10/EOS e manter áreas responsáveis, chamados e observações por alerta.

**Versão atual:** 1.3.0. A versão funcional do `index-bkp online.html` é registrada como 1.0.0.

O projeto é hospedado online no GitHub, mas não depende de backend próprio nem envia os CSVs ou suas informações para um servidor da aplicação. Todo o processamento acontece no navegador.

## Política de versão e baseline

- O `index-bkp online.html` é a baseline funcional registrada como **1.0.0**.
- O `index.html` ativo deve exibir sempre a versão atual no título da página e no cabeçalho visual.
- A cada atualização publicada, aumente a versão conforme a alteração, atualize o `README.md`, o `CHANGELOG.md` e os identificadores visuais do `index.html`.
- Não reutilize uma versão já publicada; registre no changelog o que foi adicionado, alterado ou corrigido.
- Versões pré-alfa somente devem ser registradas quando houver um histórico comprovável de builds ou entregas intermediárias.

## Funcionalidades

- Importação de CSV atual do Zabbix.
- Importação opcional de levantamento anterior para comparação.
- Detecção automática de separador `,`, `;` ou tabulação.
- Decodificação de CSV em UTF-8 e fallback para Windows-1252.
- Indicadores de alertas ativos, backlog, alertas recentes, hosts distintos, chamados e datas não classificadas.
- Gráficos dos principais problemas/triggers e hosts dos últimos 7 dias.
- Filtragem por host, severidade, idade e texto.
- Tabela operacional editável com área responsável, chamado e observações.
- Seleção individual ou em massa na tabela operacional, com seleção de hosts semelhantes.
- Aplicação em massa de área responsável, chamado e observações com confirmação.
- Sugestões de áreas já utilizadas.
- Salvamento local das anotações, larguras das colunas e dos dois últimos arquivos no navegador.
- Timestamp UTC nos exports para detectar levantamentos anteriores.
- Comparação com levantamento anterior por ID de evento ou dados de fallback.
- Resumo executivo editável e exportável.
- Temas **Vanilla**, **Escuro** e **Voke**.
- Exportação em CSV, HTML e TXT.
- Layout preparado para impressão.

## Uso rápido

1. Acesse a URL de hospedagem publicada no GitHub/GitHub Pages em um navegador moderno.
2. Em **CSV atual do Zabbix**, selecione o CSV com os alertas ativos.
3. Opcionalmente, em **Tabela anterior preenchida (backup CSV)**, selecione um levantamento anterior ou um CSV exportado pela própria ferramenta.
4. Clique em **Processar arquivos**.
5. Consulte os indicadores, filtre os alertas e preencha os campos operacionais.
6. Use os botões de exportação para gerar os arquivos necessários ao relatório ou acompanhamento.

Caso precise executar uma cópia local durante desenvolvimento, sirva a pasta em um servidor HTTP:

```powershell
cd "C:\caminho\para\Analisador-Zabbix"
py -m http.server 8080
```

Depois, acesse `http://localhost:8080`.

Também é possível abrir o arquivo diretamente no navegador, mas o comportamento de recursos como armazenamento local, área de transferência e permissões pode variar conforme o navegador e a forma de execução. Na versão publicada, use a URL oficial da hospedagem no GitHub.

## Arquivo atual do Zabbix

O CSV atual precisa conter uma coluna de data de abertura e uma coluna de problema/trigger. Para o fluxo completo, também deve conter uma coluna reconhecida de host.

Aliases reconhecidos automaticamente incluem:

| Tipo | Exemplos aceitos |
| --- | --- |
| Data de abertura | `Time`, `Problem time`, `Date`, `Data`, `Data de abertura`, `Abertura`, `Início`, `Clock` |
| Problem/Trigger | `Problem / Trigger`, `Problem`, `Trigger`, `Problema`, `Description`, `Descrição`, `Name` |
| Host | `Host`, `Device`, `Equipamento` |
| Severidade | `Severity`, `Severidade`, `Priority`, `Prioridade` |
| ID do evento | `Event ID`, `EventID`, `ID evento`, `ID do evento`, `ID de evento` |

Não há nomes fixos exclusivos: a ferramenta procura correspondências normalizadas por aliases e, em seguida, por partes desses nomes. Caso uma coluna não seja reconhecida, ajuste o cabeçalho do CSV ou renomeie a coluna para um dos exemplos.

O CSV atual deve representar os **alertas ativos** no momento da exportação.

## Levantamento anterior

O segundo arquivo é opcional e serve para recuperar dados operacionais e comparar levantamentos.

Ao comparar:

- alertas encontrados nos dois levantamentos são classificados como **persistentes**;
- alertas presentes somente no atual são classificados como **novos**;
- alertas presentes somente no anterior são classificados como **não presentes**.

A ferramenta tenta corresponder primeiro pelo ID do evento. Quando o ID não existe nos dois registros, usa como chave:

`Host + Problem/Trigger + data/hora original de abertura`

Datas inválidas ou ausentes não podem usar a chave de fallback e não são consideradas correspondentes por esse método.

> “Não presente” indica apenas ausência no arquivo atual. Não afirma que o alerta foi resolvido, reconhecido ou normalizado no Zabbix.

Os campos abaixo podem ser recuperados de um levantamento anterior ou de um backup exportado pela aplicação:

- Área responsável;
- Chamado;
- Observações.

Os campos não vazios do backup têm prioridade. Um campo vazio no backup não apaga uma anotação local válida.

## Datas e classificações

A ferramenta aceita:

- datas ISO 8601, incluindo datas com fuso;
- formatos separados por `-`, `/` ou `.`;
- data e hora;
- horas no formato 12h com `AM`/`PM`, quando reconhecíveis.

Quando o ano não é colocado em posição inicial e a data é ambígua, a interpretação usa a convenção brasileira (dia/mês/ano).

No momento do processamento, cada data é classificada em relação à hora do navegador:

- **Backlog**: data anterior ao limite de 7 dias;
- **Últimos 7 dias**: data dentro das últimas 168 horas;
- **Não classificado**: data ausente, inválida ou posterior ao momento atual.

Datas futuras são classificadas como não classificadas.

Os gráficos e as tabelas “últimos 7 dias” usam essa classificação.

## Severidades

Os valores reconhecidos incluem os nomes padrão do Zabbix e os códigos de 0 a 5:

| Código | Rótulo padrão | Referência |
| --- | --- | --- |
| 0 | Not classified | Sem classificação de criticidade |
| 1 | Information | Informativo |
| 2 | Warning | Atenção |
| 3 | Average | Criticidade média |
| 4 | High | Criticidade alta |
| 5 | Disaster | Criticidade máxima |

A interface também aceita algumas variantes em português e abreviações, como `Não classificado`, `Informação`, `Aviso`, `Alta`, `Desastre` e `Info`.

Valores não reconhecidos são preservados na tabela e agrupados como severidade não reconhecida/ausente.

## Campos operacionais

Na seção **Controle operacional dos alertas**, é possível editar:

- Área responsável;
- Chamado;
- Observações.

As áreas usadas anteriormente aparecem como sugestões. O usuário também pode digitar uma área nova.

As larguras das colunas da tabela podem ser ajustadas arrastando os divisores dos cabeçalhos ou usando as teclas de seta esquerda/direita quando o divisor estiver focado.

Os filtros afetam a tabela exibida, mas o exportador CSV da tabela utiliza todos os registros importados.

Todos os cabeçalhos da tabela podem ser clicados para ordenar os registros. O primeiro clique usa a ordem padrão da coluna (por exemplo, data mais antiga primeiro e criticidade maior primeiro); novos cliques alternam entre crescente e decrescente. A direção ativa é indicada pela seta no cabeçalho. Datas, classificações e severidades são ordenadas pelos respectivos valores lógicos, e não apenas pelo texto exibido.

## Resumo executivo

A seção **Resumo executivo editável** gera automaticamente três parágrafos:

1. panorama geral, backlog e alertas recentes;
2. principais hosts recentes;
3. principais triggers/problemas recentes.

O texto pode ser alterado antes de copiar ou exportar.

## Exportações

| Botão | Arquivo gerado | Conteúdo |
| --- | --- | --- |
| Exportar tabela CSV (Excel) | `controle_alertas_zabbix.csv` | Todos os alertas atuais e campos operacionais |
| Exportar tabela HTML | `controle_alertas_zabbix_tabela.html` | Todos os alertas atuais em tabela HTML |
| Exportar não presentes CSV | `alertas_nao_presentes.csv` | Alertas da comparação marcados como não presentes |
| Exportar resumo TXT | `resumo_zabbix_l10.txt` | Texto atual do resumo executivo |
| Exportar relatório HTML | `resumo_zabbix_l10.html` | Resumo executivo em documento HTML |

O CSV usa separador ponto e vírgula (`;`) e é salvo em UTF-8 com BOM para melhorar a compatibilidade com Excel.
Os CSVs e HTMLs exportados pela ferramenta mantêm nomes fixos para substituição fácil e incluem a data/hora UTC de exportação nos metadados. Ao selecionar um levantamento anterior mais antigo que o arquivo atual, o site exige confirmação antes de prosseguir.

## Armazenamento local e privacidade

O aplicativo publicado no GitHub funciona no navegador e não envia arquivos ou dados para uma API ou serviço externo da aplicação.

A hospedagem GitHub entrega os arquivos da página (`index.html`, scripts e recursos). A análise dos CSVs ocorre no dispositivo do usuário. O conteúdo dos arquivos não é armazenado pela aplicação em um banco de dados remoto.

O navegador pode guardar:

- anotações por alerta, usando ID de evento ou uma chave baseada em host, problema e data;
- larguras das colunas;
- tema selecionado.
- os dois últimos arquivos processados, usando IndexedDB.

Os dados ficam no armazenamento persistente do navegador da origem publicada (normalmente `localStorage`). Em linguagem cotidiana, é comum chamá-los de “dados em cache”, mas tecnicamente o `localStorage` não é o cache HTTP utilizado pelo navegador para recursos da página. Limpar dados do site, limpar o armazenamento do navegador ou usar outro navegador/perfil pode removê-los ou torná-los indisponíveis.

A hospedagem online não sincroniza anotações entre navegadores, computadores ou perfis. O mesmo navegador, perfil e origem da página são necessários para reutilizar os dados gravados. Trocas de domínio, HTTP/HTTPS ou ambiente também podem alterar a origem e o armazenamento visível.

O botão **Limpar arquivos** limpa a tela e os arquivos selecionados, mas mantém as anotações já salvas no navegador.
O mesmo botão também remove os arquivos restauráveis salvos no IndexedDB.

Exporte os dados regularmente. A ferramenta não substitui um banco de dados, backup corporativo ou histórico institucional.

## Temas

O tema pode ser selecionado no canto superior direito:

- **Vanilla**: tema claro padrão;
- **Escuro**;
- **Voke**.

A preferência é salva no navegador.

## Estrutura do projeto

```text
Analisador-Zabbix/
├── index.html  # Interface, estilos e lógica da aplicação
├── README.md   # Esta documentação
└── LICENSE     # Licença GNU GPL v3
```

O projeto não possui etapa de compilação nem dependências externas.

## Desenvolvimento e testes rápidos

Como o projeto consiste em um único `index.html`, não há um processo de build.

Para uma verificação rápida:

1. Sirva a pasta com um servidor HTTP local.
2. Abra o endereço informado pelo servidor.
3. Teste com um CSV contendo pelo menos `Time`, `Host` e `Problem`.
4. Teste arquivos com separadores vírgula, ponto e vírgula e tabulação.
5. Teste UTF-8 e Windows-1252.
6. Confirme as datas, severidades, filtros, exportações e persistência no navegador.
7. Confirme que o contador "Exibindo X de Y alertas" aparece e que as linhas da tabela são renderizadas.

Recomendação de CSV mínimo para testes:

```csv
Time;Host;Problem;Severity;Event ID
28/12/2026 10:00;servidor-01;CPU elevada;High;1001
28/12/2026 09:30;servidor-02;Interface indisponível;Disaster;1002
```

## Solução de problemas

### Cabeçalho não reconhecido

Confira se o arquivo possui uma coluna de data de abertura e uma de Problem/Trigger. Para o CSV atual, também é necessária uma coluna Host reconhecida. Renomeie o cabeçalho para um dos aliases documentados ou ajuste o arquivo.

### CSV não abre ou colunas aparecem incorretas

- confirme se o arquivo contém cabeçalho e ao menos uma linha de dados;
- verifique aspas não fechadas;
- confirme o separador;
- tente salvar o arquivo como UTF-8;
- remova quebras de linha/aspas incorretas no cabeçalho.
- se o contador aparecer, mas os dados não forem exibidos, recarregue a página sem cache (`Ctrl+F5`) para atualizar o `index.html` publicado.

### A tabela para de renderizar

Se o CSV for carregado e a quantidade de alertas for reconhecida, mas as linhas não forem exibidas, atualize a página para a versão mais recente do `index.html`. Uma versão antiga do HTML pode não conter o elemento de contagem `#shown` usado pela renderização atual. Limpe o cache da página quando necessário e reprocesse os arquivos.

### Datas ficam como não classificadas

Confira se o campo está vazio, possui formato não reconhecido ou representa uma data futura. Datas com fuso explícito são tratadas por seu fuso; datas locais seguem a interpretação da aplicação.

### Não há correspondência com o levantamento anterior

Verifique se os ID de evento são consistentes nos dois arquivos. Se não forem, confirme se host, problem/trigger e data/hora original permanecem iguais. Pequenas diferenças de texto, acentuação ou data impedem a correspondência por fallback.

### Anotações não reaparecem

Confirme que está usando o mesmo navegador/perfil/origem publicados no GitHub e que os dados do site não foram removidos. URLs diferentes da aplicação, como `file://`, domínio alternativo ou `localhost`, podem usar áreas de armazenamento distintas.

### Copiar resumo não funciona

Em ambientes sem permissões adequadas para área de transferência, use o botão, selecione o texto no campo e pressione `Ctrl+C`. Para a cópia automática, preferencialmente use o navegador em `localhost` ou HTTPS.

## Limitações conhecidas

- É uma aplicação cliente hospedada no GitHub; não consulta nem altera o Zabbix.
- Não há autenticação ou sincronização entre computadores.
- Os dados persistentes dependem do armazenamento do navegador na origem publicada e não devem ser tratados como armazenamento remoto ou backup garantido.
- Não há detecção automática de resolução baseada em histórico; a aba anterior apenas permite indicar itens não presentes no arquivo atual.
- Nomes de host, problem/trigger e datas devem ser compatíveis para a comparação por fallback.
- Dados locais dependem das políticas e limites do navegador.
- Conjuntos muito grandes podem afetar o desempenho de filtragem e renderização.

## Licença

Este projeto está licenciado sob a **GNU General Public License v3**. Consulte o arquivo [LICENSE](LICENSE).
