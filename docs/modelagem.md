# Modelagem – Cabe no bolso

## Diagrama de classes

O diagrama abaixo está em Mermaid e é desenhado automaticamente pelo GitHub ao abrir este arquivo.

```mermaid
classDiagram
    direction TB

    class Serializable {
        <<interface>>
    }

    class Participante {
        -int codigo
        -String nome
        -BigDecimal orcamento
        +Participante(int, String, BigDecimal)
        +getCodigo() int
        +getNome() String
        +getOrcamento() BigDecimal
        +setNome(String) void
        +setOrcamento(BigDecimal) void
    }

    class Despesa {
        <<abstract>>
        -String descricao
        -BigDecimal valor
        -List~Participante~ participantes
        +getDescricao() String
        +getValor() BigDecimal
        +getParticipantes() List~Participante~
        +setDescricao(String) void
        +setValor(BigDecimal) void
        +setParticipantes(List) void
        +calcularValorIndividual(Participante) BigDecimal
        +getTipo() String
        #participa(Participante) boolean
        #participantesOrdenados() List~Participante~
        #valorEmCentavos() long
    }

    class DespesaFixa {
        +calcularValorIndividual(Participante) BigDecimal
        +getTipo() String
    }

    class DespesaPorPessoa {
        +calcularValorIndividual(Participante) BigDecimal
        +getTipo() String
    }

    class Planejamento {
        -List~Participante~ participantes
        -List~Despesa~ despesas
        +adicionarParticipante(Participante) void
        +alterarParticipante(int, String, BigDecimal) void
        +excluirParticipante(int) void
        +adicionarDespesa(Despesa) void
        +alterarDespesa(int, Despesa) void
        +excluirDespesa(int) void
        +buscarParticipante(int) Participante
        +calcularTotalIndividual(Participante) BigDecimal
        +calcularCustoTotal() BigDecimal
        +calcularExcessoOrcamento(Participante) BigDecimal
        +estaDentroDoOrcamento(Participante) boolean
        -exigirParticipante(int) Participante
        -validarVinculos(Despesa) void
    }

    class Persistencia {
        <<interface>>
        +salvar(Planejamento, String) void
        +carregar(String) Planejamento
    }

    class PersistenciaArquivo {
        +salvar(Planejamento, String) void
        +carregar(String) Planejamento
    }

    class PlanejamentoController {
        -Planejamento planejamento
        -Persistencia persistencia
        +adicionarParticipante(int, String, BigDecimal) void
        +alterarParticipante(int, String, BigDecimal) void
        +excluirParticipante(int) void
        +adicionarDespesa(String, BigDecimal, String, List) void
        +alterarDespesa(int, String, BigDecimal, String, List) void
        +excluirDespesa(int) void
        +salvar(String) void
        +carregar(String) void
        +getPlanejamento() Planejamento
        -resolverParticipantes(List) List~Participante~
        -criarDespesa(String, BigDecimal, String, List) Despesa
    }

    class TelaPrincipal {
        <<JFrame>>
        -PlanejamentoController controller
        -atualizarTabelas() void
        -executar(Runnable) void
        -decimal(String) BigDecimal
        -salvar() void
        -carregar() void
    }

    class Main {
        +main(String[]) void
    }

    Serializable <|.. Participante
    Serializable <|.. Despesa
    Serializable <|.. Planejamento

    Despesa <|-- DespesaFixa
    Despesa <|-- DespesaPorPessoa

    Planejamento "1" o-- "*" Participante
    Planejamento "1" *-- "*" Despesa
    Despesa "*" --> "1..*" Participante

    Persistencia <|.. PersistenciaArquivo
    Persistencia ..> Planejamento

    PlanejamentoController --> Planejamento
    PlanejamentoController --> Persistencia
    TelaPrincipal --> PlanejamentoController
    Main ..> TelaPrincipal
    Main ..> PlanejamentoController
    Main ..> PersistenciaArquivo
```

## Justificativa das relações

| Relação | Justificativa |
|---|---|
| `DespesaFixa` e `DespesaPorPessoa` herdam de `Despesa` | As duas têm os mesmos dados (descrição, valor, participantes) e as mesmas validações. Só muda a regra de cálculo, então a herança evita repetição e permite polimorfismo. |
| `Planejamento` **compõe** `Despesa` (losango preenchido) | Uma despesa só existe dentro de um planejamento: ao excluir o planejamento, as despesas deixam de ter sentido. |
| `Planejamento` **agrega** `Participante` (losango vazio) | Os participantes são cadastrados no planejamento, mas também são referenciados pelas despesas, ou seja, são compartilhados. |
| `Despesa` → `Participante` (1..*) | Toda despesa precisa de pelo menos um participante. A regra é validada em `Despesa.setParticipantes`. |
| `PersistenciaArquivo` implementa `Persistencia` | O controller depende só da interface. Dá para trocar a forma de guardar os dados (JSON, banco de dados) sem alterar o controller. |
| `PlanejamentoController` conhece `Planejamento` e `Persistencia` | A tela não manipula o modelo diretamente: ela chama o controller, que converte códigos em objetos e escolhe o tipo certo de despesa. |
| `TelaPrincipal` → `PlanejamentoController` | A view só cuida da interface e da formatação. Nenhuma regra de negócio fica na tela. |
| `Participante`, `Despesa` e `Planejamento` são `Serializable` | É o que permite salvar o planejamento inteiro com `ObjectOutputStream`. |

## Justificativa das operações principais

- **`Despesa.calcularValorIndividual(Participante)`:** é o ponto de polimorfismo. O `Planejamento` soma os valores individuais sem saber o tipo de cada despesa.
- **`DespesaFixa.calcularValorIndividual`:** trabalha em centavos (`long`) para não perder dinheiro com arredondamento. O resto da divisão é distribuído de 1 em 1 centavo pelos participantes de menor código, e assim a soma das partes é sempre igual ao valor total. Exemplo: R$ 1.000,00 entre 3 pessoas resulta em 333,34 + 333,33 + 333,33.
- **`Planejamento.excluirParticipante`:** bloqueia a exclusão de quem tem despesas vinculadas, para não deixar despesas com participantes que não existem mais.
- **`Planejamento.adicionarDespesa` e `alterarDespesa`:** validam, em `validarVinculos`, se todos os participantes da despesa estão cadastrados.
- **`Planejamento.calcularExcessoOrcamento` e `estaDentroDoOrcamento`:** concentram a regra de "cabe no bolso", e a tela apenas exibe o resultado.
- **Getters que devolvem cópia da lista:** `getParticipantes()` e `getDespesas()` devolvem uma nova lista, o que protege o estado interno contra alterações externas.
- **`PlanejamentoController.carregar`:** só substitui o planejamento atual depois que o arquivo foi lido com sucesso. Se a leitura falhar, os dados da tela são preservados.

## Coleções genéricas e justificativa

| Coleção | Onde | Justificativa |
|---|---|---|
| `List<Participante>` (`ArrayList`) | `Planejamento` | Mantém a ordem de cadastro e tem custo baixo para o tamanho esperado (poucas pessoas). A unicidade do código é garantida por `adicionarParticipante`, que consulta `buscarParticipante` antes de inserir. |
| `List<Despesa>` (`ArrayList`) | `Planejamento` | As despesas são editadas e excluídas por **índice**, que é o mesmo da linha da tabela na tela. Uma lista preserva essa correspondência, o que um `Set` ou um `Map` não faria. |
| `List<Participante>` | `Despesa` | Guarda quem participa. A cópia é feita em `setParticipantes`, que rejeita nulos e repetidos. |
| `List<Integer>` | `PlanejamentoController` | Recebe da tela os códigos dos participantes marcados. O controller os converte em objetos. |
| Declaração pela interface `List` | Todas | Os atributos e parâmetros usam o tipo `List`, e não `ArrayList`, o que permite trocar a implementação sem alterar o resto do código. |

Como `Map<Integer, Participante>` seria uma alternativa para a busca por código, a escolha pela lista se deve à necessidade de manter a ordem de cadastro e à simplicidade. Com poucos participantes, a busca linear não representa custo relevante.

## Tratamento de exceções

| Exceção | Quando ocorre | Quem trata |
|---|---|---|
| `IllegalArgumentException` | Entrada inválida: campo vazio, código duplicado ou não positivo, valor menor ou igual a zero, despesa sem participante, participante não cadastrado. | O modelo lança, o controller repassa e a `TelaPrincipal` (`executar`) mostra a mensagem em um diálogo. |
| `IllegalStateException` | Exclusão de participante com despesas vinculadas. | Mesmo caminho acima. |
| `NumberFormatException` | Campo numérico vazio ou com formato inválido (código, orçamento ou valor). | Capturada em `TelaPrincipal.executar`, que mostra "Valor numérico inválido. Preencha o campo com um número (ex.: 25,50)." |
| `IOException` e `ClassNotFoundException` | Arquivo ausente, corrompido ou com conteúdo que não é um `Planejamento`. | A `TelaPrincipal` (`carregar` e `salvar`) mostra a mensagem. Em caso de falha no carregamento, o planejamento em uso é preservado. |

Os dados são validados **antes** de qualquer alteração (por exemplo, a nova despesa é criada e validada antes de substituir a antiga em `alterarDespesa`), por isso uma entrada recusada não altera o estado anterior.

## Fluxo de uma ação pela arquitetura MVC

Exemplo: o usuário adiciona uma despesa.

1. **View (`TelaPrincipal`):** lê descrição, valor, tipo e participantes marcados e converte o valor com `decimal()`.
2. **Controller (`PlanejamentoController.adicionarDespesa`):** converte os códigos em objetos `Participante` (`resolverParticipantes`) e cria `DespesaFixa` ou `DespesaPorPessoa` (`criarDespesa`).
3. **Model (`Planejamento.adicionarDespesa`):** valida os vínculos e guarda a despesa. Os construtores de `Despesa` já validaram descrição, valor e participantes.
4. **Retorno:** se tudo deu certo, a view chama `atualizarTabelas()`, que recalcula totais e situações consultando o modelo. Se houve exceção, `executar()` mostra a mensagem em um diálogo e o estado anterior permanece.

## Tratamento dos centavos

Os valores usam `BigDecimal` com 2 casas (`RoundingMode.HALF_UP`). No rateio fixo, o valor é convertido para centavos inteiros (`long`), dividido pelo número de participantes, e o resto é distribuído de 1 em 1 centavo entre os participantes **ordenados pelo código crescente**. Assim a soma das partes é sempre igual ao valor da despesa, e o resultado é determinístico.