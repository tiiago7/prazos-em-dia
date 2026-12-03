# Validação do MVP

Os 13 testes automatizados passaram com Node.js 24.11.1. A suíte cobre validação de título, disciplina e datas civis, indicação de atraso, seleção do filtro, conclusão, reabertura e persistência dos registros. Há casos para armazenamento ilegível, falha de gravação e alterações sequenciais entre instâncias.

No Chrome, o fluxo foi conferido com o HTML aberto como arquivo local. Foram verificados cadastro, filtros, mudança de estado, recarga, atualização sequencial entre duas abas e o leiaute a 360 px.

## Reproduzir a verificação

1. Baixe e abra [a demonstração](../demonstracao.html) no navegador.
2. Cadastre uma atividade, selecione **Pendentes** e conclua o cadastro pela lista.
3. Abra **Concluídas**, reabra a atividade e recarregue. O cadastro deve continuar disponível.
4. Para rodar a suíte, extraia [o projeto](../projeto.zip) e execute `npm test` na pasta do projeto.

O pacote inclui as branches de desenvolvimento do MVP e os testes usados na verificação.
