# Prazos em Dia

MVP web para acompanhar atividades acadêmicas por disciplina, data limite e status. Este projeto de referência foi desenvolvido para uma apresentação da disciplina Engenharia de Software.

## Demonstração e código

- Baixe [demonstracao.html](demonstracao.html) e abra o arquivo local no Chrome ou no Edge. O MVP funciona offline e salva as atividades no navegador.
- Baixe e extraia [projeto.zip](projeto.zip) para acessar o código separado em MVC, a suíte automatizada, os diagramas UML editáveis, o protótipo, o quadro Kanban e o histórico Git das branches de desenvolvimento.

## Roteiro

1. Cadastre uma atividade com título, disciplina e data limite.
2. Selecione **Pendentes**, conclua a atividade e encontre-a em **Concluídas**.
3. Reabra a atividade e recarregue a página. Confira que ela permanece na lista.

## Validação

Na pasta extraída, execute `npm test` com Node.js 18 ou posterior. Os 13 testes automatizados passaram. O fluxo da interface também foi verificado no Chrome com arquivo local.
