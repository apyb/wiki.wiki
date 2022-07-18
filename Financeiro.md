## Automações

### Solicitação de Reembolso
- Formulário: https://www.ultradox.com/app/apyb-solicitacao-reembolso
- Ultradox: https://www.ultradox.com/file/1Npio95ZKLeaRC2FHXu-xp8GqHoGvRvl9

#### Etapa 1: Submissão do formulário por parte da solicitante
Pessoa solicitando reembolso preenche formulário com informações sobre os gastos e dados bancários.

#### Etapa 2: Processamento do formulário
Assim que o formulário for submetido, a automação no Ultradox começa a executar os seguintes passos:
1. Soma o valor de todos os gastos especificados no formulário.
2. Junta todos os comprovantes dos gastos enviados pelo formulário em um único PDF.
3. Salva PDF na pasta "A Pagar" no Google Drive com o nome seguindo o padrão: `{ano}-{mês}-{dia} {valor total} {código do evento} despesa reembolso para {nome da solicitante}.pdf`
4. Envia e-mail de confirmação de recebimento da solicitação para solicitante, com cópia para APyB. **Importante**: Nesse e-mail, contém o link que a APyB deve usar para continuar o processo após pagamento do reembolso for feito.

#### Etapa 3: APyB realiza pagamento do reembolso
A APyB efetua a transferência do valor a ser reembolsado para os dados bancários especificados no formulário. 

*Dúvida: precisamos fazer algum tipo de validação? Como por exemplo, checar se informações no comprovante de pagamento batem com informações da pessoa solicitando reembolso?*

#### Etapa 4: Submissão do comprovante de pagamento
Em mãos do comprovante da transferência do reembolso, a APyB precisa clicar no link presente no e-mail enviado na **Etapa 2 - Passo 4**. Ao preencher o formulário, a automação finalizará o processo executando os passos abaixo:
1. Junta o comprovante de pagamento do reembolso com os comprovantes dos gastos em um único PDF.
2. Salva PDF na pasta "Despesas" no Google Drive, com o mesmo nome do arquivo PDF gerado na etapa 2.
3. Exclui PDF com comprovantes dos gastos na pasta "A Pagar"
4. Envia e-mail de confirmação para APyB, com cópia para solicitante e comprovante anexado, informando que reembolso foi transferido.

## Remessa recebida do exterior

Após a empresa terceira realizar o pagamento do valor, a diretoria precisa fechar o câmbio da transação para que o valor seja de fato adicionado ao saldo da conta corrente.

### Valor inferior a USD 3.000

Caso o valor recebido seja inferior a USD 3.000,00 (três mil dólares), é possível realizar esse processo diretamente no internet banking. Basta acessar a opção "Central de Câmbio >> Remessa recebida do exterior". O pagamento da empresa terceira deverá aparecer na lista de remessas. Então, clique no mesmo e preencha os campos "Finalidade" como "Participação em Feira" e "Modalidade" como "Remessa do exterior". Verifique as informações de cotação da moeda exterior assim como valor de IOF e confirme o câmbio do dia. Pronto, em questão de minutos o montante já deverá aparecer no saldo da conta.

### Valor superior a USD 3.000

O processo é igual ao anterior, porém será necessário ter em mãos o Invoice enviado para a empresa terceira, assim como o contrato assinado na parceria. Estes arquivos serão anexados ao fechamento do câmbio da remessa do exterior no Internet Banking do BB.