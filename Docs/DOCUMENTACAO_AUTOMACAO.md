# 📋 Documentação de Automação - Auditoria de chamados - SIDAT
 
### Data: 05/03/2026  
### Autor: Equipe do SIDAT 
### Status: ✅ Ativo / ⚠️ Em implementação

----------------------------------------------------------

## <a name="visao-geral"></a> 🎯 Visão Geral

Este documento é um guia/referência para a automação da auditoria de chamados, nas quais possui consultas realizadas para a implementação da mesma na planilha de auditoria. Como na auditoria, nós temos critérios para avaliar se o chamado foi perfeito ou não. Os critérios nas quais usamos são:

- Usuário interessado adequado;
- Interessado responsável do chamado são diferentes; ✅
- Prioridade adequada;✅
- Item de configuração;
- Pop relacionado;✅
- Resumo adequado;
- Descrição adequada;
- Evidências adequdas anexadas?;
- Realizado de acordo com o Pop?;
- Trajetória do chamado adequada?;
- Realizada avalição de resolução do chamado?;
- Chamados relacionados(caso exista) estão adequados?
- Concluído após todos os filhos estarem finalizados?✅
- Agendamento realizado corretamente?

(Critérios com ✅ estão automatizados pela equipe)

Se quiser visualizar sobre a automação das devidas colunas citadas, clique no link para a outra página:

📄 [Interessado Responsável](Doc_interessado.litcoffee)

📄 [Prioridade](Doc_Prioridade.litcoffee)✅

📄 [POP Relacionado](#pop-relacionado)

📄 [Chamados Filhos](Doc_filhos.litcoffee)


## <a name="objetivo"></a> 🎪 Objetivo

Automatizar a auditoria de chamados.

### Benefícios:

- Economia de Tempo na auditoria
- Redução de erros humanos 
- Padronização dos critérios de avaliação
- Mais capacidade e cobertura(avaliar mais chamados)
- Deteccção mais rápida de não conformidades
- Liberação da equipe para auditar outros nucleos/processos

----------------------------------------------------------


## <a name="pre-requisito"></a> 📦 Pré-requisitos

### Softwares Necessários

- SQL Server Management;
- Excel

### Permissões

- Acesso ao banco de dados do SDM;

----------------------------------------------------------

## <a name="instalacao"></a> 💾 Instalação

### Passo 1: Solicitar acesso ao banco de dados do SDM.

### Passo 2: Baixar o SQL Server Management.

### Passo 3: Autenticar as informções no SQL Server e acessar o banco de dados.

------------------------------------------------------------------------------------------------------------------

## <a name="pop-relacionado"></a> 📄 POP Relacionado

As consultas de POP verificam se o chamado tem o link do POP anexado e se ele corresponde ao POP esperado para o resumo do chamado. Há uma consulta por núcleo:

- `A2B/A2B - POPConforme.sql`
- `COI/COI - POPConforme.sql`
- `NSTI SO/SO - POPConforme.sql`

### URLs aceitas

São considerados os anexos cujo link começa com uma destas URLs:

| Variável | Origem | URL |
|---|---|---|
| `@URL` | Wiki antiga | `https://contas.tcu.gov.br/wikiti/index.php?title=` |
| `@URL_SP` | SharePoint (WikiTI) | `https://tcucloud.sharepoint.com/sites/WikiTI/SitePages/` |

As duas são mantidas para que os chamados com links da wiki antiga continuem sendo reconhecidos. Links em outro formato, como `https://tcucloud.sharepoint.com/:u:/r/sites/...`, não são reconhecidos.

### Tratamento dos links do SharePoint

Os parâmetros (`?...`), a âncora (`#...`) e a extensão `.aspx` são removidos antes da comparação. Assim, o nome do anexo fica legível e um trecho dos parâmetros não é confundido com o código do POP.

### Observações

- **Somente leitura:** as consultas não alteram os dados do banco `mdb`. Os comandos `INSERT`, `UPDATE`, `CREATE` e `DROP` atuam apenas em tabelas temporárias (`#`) e variáveis de tabela.
- **Erro 1946 (limite de 900 bytes do índice):** ocorria na tabela `#TITLE_MAP` com links longos do SharePoint. Por isso, a coluna `Anexo` dessa tabela não tem chave primária nem índice.
- **Codificação:** salve esses arquivos em UTF-8. Se aparecer `�` ao abrir um arquivo, não salve: reabra-o com a codificação correta (no VS Code, *Reopen with Encoding* > *Western (Windows 1252)*).

----------------------------------------------------------

## <a name="contato"></a> 📞 Contato 

<b>Teams</b>:

- Victor Hugo Nunes Silva
- Lucas de Melo Lima
- Fernanda Maria Soares de Melo
---

(verificar)
**Última atualização:** 30/12/2026  
**Próxima revisão:** 09/03/2026

> Este documento será atualizado conforme melhorias forem implementadas.

----------------------------------------------------------