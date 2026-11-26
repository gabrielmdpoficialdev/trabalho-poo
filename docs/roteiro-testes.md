# Roteiro de testes – Cabe no bolso

Os testes são manuais, pela interface gráfica, e seguem o caso de referência e os testes adicionais da proposta da atividade. Compile e execute o programa conforme o README antes de começar.

Os valores monetários aparecem no formato brasileiro (`R$ 1.000,00`). As colunas **Obtido** e **Evidência** devem ser preenchidas após a execução, com o resultado visto na tela e o nome do print salvo em `evidencias/`.

## 1. Caso de referência (passeio da turma)

### Participantes

| Código | Participante | Orçamento |
|---|---|---|
| 1 | Ana | 70,00 |
| 2 | Bruno | 60,00 |
| 3 | Carla | 70,00 |

### Despesas

| Despesa | Tipo | Valor | Participantes |
|---|---|---|---|
| Transporte | Fixa | 90,00 | Ana, Bruno e Carla |
| Almoço | Por pessoa | 20,00 | Ana, Bruno e Carla |
| Atividade recreativa | Fixa | 30,00 | Ana e Carla |
| Sobremesa | Por pessoa | 10,00 | Ana, Bruno e Carla |

### Valores esperados por participante

| Pessoa | Transporte | Almoço | Atividade | Sobremesa | Total | Situação |
|---|---|---|---|---|---|---|
| Ana | 30,00 | 20,00 | 15,00 | 10,00 | **75,00** | Excedido em R$ 5,00 |
| Bruno | 30,00 | 20,00 | 0,00 | 10,00 | **60,00** | Dentro do orçamento (total igual ao limite) |
| Carla | 30,00 | 20,00 | 15,00 | 10,00 | **75,00** | Excedido em R$ 5,00 |

Custo total esperado: **R$ 210,00**.

## 2. Testes obrigatórios

Execute na ordem indicada, pois alguns casos usam o estado deixado pelo anterior. Comece com o programa recém-aberto.

| ID | Cenário | Entrada (passos) | Resultado esperado | Obtido | Evidência |
|---|---|---|---|---|---|
| R01 | Caso de referência | Cadastre os 3 participantes e as 4 despesas das tabelas acima. Abra a aba **Resumo**. | Totais: Ana R$ 75,00, Bruno R$ 60,00, Carla R$ 75,00. Situações como na tabela acima. Custo total R$ 210,00. |Os totais e as situações dos participantes foram apresentados corretamente, totalizando R$ 210,00. | `evidencias/obrigatorios/R01- Caso de referência.png` |
| S01 | Salvar | Clique em **Salvar** com o caso de referência na tela. | Aviso "Planejamento salvo com sucesso." O arquivo `dados/planejamento.dat` é criado. | Planejamento salvo com sucesso e arquivo gerado no caminho esperado. | `evidencias/obrigatorios/S01- Salvar.png` |
| A03 | Alteração de orçamento | Selecione Ana → **Alterar selecionado** e mude o orçamento para 80,00. | O total de Ana continua R$ 75,00 e a situação passa a **Dentro do orçamento**. Os demais não mudam. Custo total R$ 210,00. | Orçamento de Ana alterado para R$ 80,00, com situação atualizada para dentro do orçamento. | `evidencias/obrigatorios/A03- Alteração de orçamento.png, A03- Alteração de orçamento pt2.png` |
| L01 | Restaurar o caso original | Clique em **Carregar** (restaura o arquivo salvo no S01). | Ana volta com orçamento R$ 70,00 e situação "Excedido em R$ 5,00". Nenhum registro duplicado. | Planejamento original recuperado corretamente, sem duplicação de registros. | `evidencias/obrigatorios/L01- Restaurar o caso original.png` |
| A04 | Exclusão de despesa | Na aba Despesas, selecione Atividade recreativa → **Excluir selecionada**. | Cada participante fica com R$ 60,00. Custo total R$ 180,00. Todos dentro do orçamento. | Despesa excluída com sucesso. Os totais foram recalculados para R$ 60,00 por participante. | `evidencias/obrigatorios/A04- Exclusão de despesa.png` |
| S02 | Salvar e reiniciar | Feche o programa, abra de novo (tabelas vazias) e clique em **Carregar**. Clique em Carregar uma segunda vez. | Voltam os 3 participantes e as 4 despesas do caso principal, com custo total R$ 210,00. Na segunda carga nada é duplicado. | Os dados foram recuperados após reiniciar o programa. A segunda carga não duplicou os registros. | `evidencias/obrigatorios/S02- Salvar e reiniciar.png, S02- Salvar e reiniciar pt2.png` |
| C01 | Centavos no rateio | Programa recém-aberto: cadastre os códigos 1, 2 e 3 com qualquer nome e orçamento 100,00. Cadastre uma despesa **Fixa** de 100,00 com os 3 participantes. | Totais: código 1 = R$ 33,34, código 2 = R$ 33,33, código 3 = R$ 33,33. Custo total R$ 100,00. | Rateio realizado corretamente, com R$ 33,34 para o código 1 e R$ 33,33 para os códigos 2 e 3. | `evidencias/obrigatorios/C01- Centavos no rateio.png` |
| I01 | Despesa sem participantes | Adicionar despesa sem marcar nenhum participante. | Mensagem "Selecione pelo menos um participante." Nenhum dado é alterado. | Mensagem de validação apresentada corretamente, sem alteração dos dados. | `evidencias/obrigatorios/I01- Despesa sem participantes.png, I01- Despesa sem participantes pt2.png` |
| I02 | Valor negativo | Adicionar despesa com valor -10,00 e participantes marcados. | Mensagem "O valor deve ser maior que zero." Nenhum dado é alterado. | Valor negativo rejeitado com a mensagem esperada, sem alteração dos dados. | `evidencias/obrigatorios/I02- Valor negativo.png, I02- Valor negativo pt2.png` |
| I03 | Campo vazio | Adicionar despesa com descrição vazia (e outra tentativa com valor vazio). | Mensagem de erro e nenhum dado alterado. Para a descrição: "A descrição não pode ficar vazia." | Campos vazios rejeitados com as mensagens de validação esperadas. | `evidencias/obrigatorios/I03- Campo vazio Descrição.png, I03- Campo vazio valor.png` |
| F01 | Arquivo ausente | Renomeie ou apague `dados/planejamento.dat`, abra o programa, cadastre um participante e clique em **Carregar**. | Mensagem "Não foi possível carregar o arquivo. O planejamento atual foi preservado." O participante cadastrado continua na tela. | Mensagem de erro apresentada e planejamento atual preservado mesmo sem o arquivo. | `evidencias/obrigatorios/F01- Arquivo ausente.png` |
| F02 | Arquivo inválido | Substitua `dados/planejamento.dat` por um arquivo de texto qualquer e clique em **Carregar**. | A mesma mensagem de erro e os dados na tela preservados. | Arquivo inválido identificado, com mensagem de erro e dados atuais preservados. | `evidencias/obrigatorios/F02- Arquivo inválido.png` |
| F03 | Iniciar vazio | Abra o programa sem o arquivo `dados/planejamento.dat`. | O programa abre com as tabelas vazias e permite cadastrar normalmente. | Programa iniciado normalmente com as tabelas vazias, permitindo novos cadastros. | `evidencias/obrigatorios/F03- Iniciar vazio.png` |

## 3. Validações adicionais

Testes complementares das demais regras de validação. Use o caso de referência carregado.

| ID | Ação | Resultado esperado | Obtido | Evidência |
|---|---|---|---|---|
| V01 | Adicionar participante com código já existente (por exemplo, 1). | Código já cadastrado. | Apareceu a mensagem "Código já cadastrado." e o participante não foi adicionado. | `evidencias/validacoes/V01- Adicionar participantes com código já existente.png` |
| V02 | Adicionar participante com código 0. | O código deve ser positivo. | O sistema recusou o cadastro com a mensagem "O código deve ser positivo." | `evidencias/validacoes/V02- Adicionar participante com código 0.png` |
| V03 | Adicionar participante com nome vazio. | O nome não pode ficar vazio. | Foi exibido "O nome não pode ficar vazio." e nenhum participante foi criado. | `evidencias/validacoes/V03- Adicionar participante com nome vazio.png` |
| V04 | Adicionar participante com orçamento -10. | O orçamento deve ser maior ou igual a zero. | Apareceu "O orçamento deve ser maior ou igual a zero." e o valor negativo foi recusado. | `evidencias/validacoes/V04- Adicionar participante com orçamento -10.png` |
| V05 | Adicionar participante com orçamento 0. | Aceito. Orçamento igual a zero é válido. | O participante foi cadastrado normalmente, com orçamento de R$ 0,00. | `evidencias/validacoes/V05- Adicionar participante com orçamento 0.png, V05- Adicionar participante com orçamento 0 pt2.png` |
| V06 | Adicionar despesa com valor 0. | O valor deve ser maior que zero. | O sistema mostrou "O valor deve ser maior que zero." e a despesa não foi criada. | `evidencias/validacoes/V06- Adicionar despesa com valor 0.png` |
| V07 | Excluir a participante Ana (que tem despesas). | Participante possui despesas vinculadas. | Apareceu "Participante possui despesas vinculadas." e a Ana continuou na lista. | `evidencias/validacoes/V07- Excluir o participante Ana(que tem despesas).png` |
| V08 | Com o programa recém-aberto, clicar em Adicionar despesa. | Cadastre participantes antes das despesas. | Foi exibido "Cadastre participantes antes das despesas." e o formulário não abriu. | `evidencias/validacoes/V08- Com o programa recém-aberto, clicar em Adicionar despesa.png` |
| V09 | Clicar em Alterar ou Excluir sem selecionar nenhuma linha. | Selecione um participante. (ou) Selecione uma despesa. | O sistema avisou "Selecione um participante." (ou "Selecione uma despesa."), sem alterar nada. | `evidencias/validacoes/V09- Clicar em Alterar ou Excluir sem selecionar nenhuma linha.png` |
| V10 | Cadastrar uma despesa com valor `1.234,56`. | O valor é aceito e aparece como R$ 1.234,56. | O valor foi aceito e a despesa apareceu na tabela como R$ 1.234,56. | `evidencias/validacoes/V10- Cadastrar uma despesa com valor 1.234,56.png` |

## 4. Arquivo de exemplo

Para gerar o arquivo de exemplo da entrega, faça apenas o R01 e clique em **Salvar** (S01). Copie `dados/planejamento.dat` para `dados/exemplo/planejamento-exemplo.dat` e envie ao repositório.

## 5. Evidências

Os prints ficam na pasta `evidencias/`, separados em duas subpastas. O nome de cada arquivo começa com o ID do caso, seguido de uma descrição curta (por exemplo, R01- Caso de referência.png):

```
evidencias/
├── obrigatorios/   → R01, S01, A03, L01, A04, S02, C01, I01 a I03, F01 a F03
└── validacoes/     → V01 a V10
```