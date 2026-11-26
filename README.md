# Cabe no bolso – Planejador de despesas compartilhadas

Aplicação desktop em Java (Swing) para planejar despesas divididas entre um grupo de pessoas. Cada participante tem um orçamento, e o sistema mostra quanto cada um vai gastar e se ele cabe no bolso.

Trabalho final da disciplina de Programação Orientada a Objetos.

## Funcionalidades

- Cadastro, alteração e exclusão de **participantes** (código, nome e orçamento).
- Cadastro, alteração e exclusão de **despesas**, de dois tipos:
  - **Fixa:** o valor total é dividido entre os participantes selecionados. A divisão é feita em centavos e o resto é distribuído de 1 em 1 centavo, começando pelos participantes de menor código.
  - **Por pessoa:** cada participante selecionado paga o valor integral.
- **Resumo** com o total de cada participante, a situação em relação ao orçamento ("Dentro do orçamento" ou "Excedido em R$ X") e o custo total do grupo.
- **Salvar e carregar** o planejamento em arquivo (serialização de objetos Java).

## Requisitos

| Item | Versão |
|---|---|
| JDK | **16 ou superior** (o código usa `Stream.toList()`). Recomendado: Eclipse Temurin 21 ou 25 (LTS) |
| Dependências externas | Nenhuma. O Swing já faz parte do JDK |
| Ambiente | Sistema com interface gráfica (Windows, macOS ou Linux com desktop) |

Para conferir a instalação:

```bash
javac -version
java -version
```

## Organização das pastas

```
.
├── README.md
├── .gitignore
├── src/
│   ├── Main.java                         # ponto de entrada
│   ├── controller/
│   │   └── PlanejamentoController.java   # liga a tela ao modelo
│   ├── model/
│   │   ├── Participante.java
│   │   ├── Despesa.java                  # classe abstrata
│   │   ├── DespesaFixa.java
│   │   ├── DespesaPorPessoa.java
│   │   └── Planejamento.java             # regras e cálculos
│   ├── persistence/
│   │   ├── Persistencia.java             # interface
│   │   └── PersistenciaArquivo.java      # implementação com serialização
│   └── view/
│       └── TelaPrincipal.java            # interface gráfica (Swing)
├── docs/
│   ├── modelagem.md                      # diagrama de classes e justificativas
│   └── roteiro-testes.md                 # dados e casos de teste
├── evidencias/                           # prints dos testes
│   ├── obrigatorios/                     # R01, S01, A03, L01, A04, S02, C01, I01-I03, F01-F03
│   └── validacoes/                       # V01 a V10
└── dados/
    └── exemplo/                          # arquivo .dat de exemplo
```

## Compilação

Execute os comandos na **raiz do projeto**.

**Linux / macOS:**

```bash
mkdir -p out
javac -encoding UTF-8 -d out src/Main.java src/controller/*.java src/model/*.java src/persistence/*.java src/view/*.java
```

**Windows (CMD):**

```bat
mkdir out
javac -encoding UTF-8 -d out src\Main.java src\controller\*.java src\model\*.java src\persistence\*.java src\view\*.java
```

## Execução

Ainda na raiz do projeto:

```bash
java -cp out Main
```

### Gerar um .jar (opcional)

```bash
jar --create --file cabenobolso.jar --main-class Main -C out .
java -jar cabenobolso.jar
```

## Salvamento e recuperação

- O botão **Salvar** grava o planejamento em `dados/planejamento.dat`. A pasta `dados` é criada automaticamente se não existir.
- O botão **Carregar** lê esse mesmo arquivo e substitui o planejamento atual.
- Se o arquivo não existir ou for inválido, o programa mostra uma mensagem de erro e **preserva** o planejamento que estava na tela.
- O caminho é relativo à pasta de onde o programa foi iniciado. Por isso, **execute sempre da raiz do projeto**.

### Usando o arquivo de exemplo

O arquivo de exemplo fica em `dados/exemplo/`. Para carregá-lo no programa, copie-o para o caminho que o botão Carregar usa:

```bash
# Linux / macOS
mkdir -p dados
cp dados/exemplo/planejamento-exemplo.dat dados/planejamento.dat
```

```bat
:: Windows (CMD)
mkdir dados
copy dados\exemplo\planejamento-exemplo.dat dados\planejamento.dat
```

Depois, abra o programa e clique em **Carregar**.

## Como reproduzir os testes

Os testes são manuais, pela interface, e seguem o caso de referência e os testes adicionais da proposta da atividade. O passo a passo, com entrada, resultado esperado, resultado obtido e evidência de cada caso, está em [`docs/roteiro-testes.md`](docs/roteiro-testes.md). Os prints ficam na pasta [`evidencias/`](evidencias/).

Casos cobertos:

- caso de referência do passeio (total de R$ 210,00; Ana e Carla excedem R$ 5,00 cada);
- centavos no rateio (R$ 100,00 entre 3 códigos: 33,34 + 33,33 + 33,33);
- entradas inválidas (sem participantes, valor negativo, campo vazio);
- alteração de orçamento e exclusão de despesa, com recálculo dos totais;
- salvar e reiniciar sem duplicar registros;
- arquivo ausente ou inválido, preservando o planejamento em uso.

## Modelagem

O diagrama de classes e as justificativas das relações e operações principais estão em [`docs/modelagem.md`](docs/modelagem.md).

## Autores

| Nome completo | Implementação | Integração | Validação | Documentação |
|---|---|---|---|---|
| Ana Thaís Alves Lobo | Pacote `model` (`Despesa`, `DespesaFixa`, `DespesaPorPessoa`) | Ligação do model com o controller | Testes R01, C01, A03 | Modelagem (UML) |
| Daysiane Lima da Silva | `Participante` e `Planejamento` | Integração MVC final | Testes A04, L01 | Relatório em PDF |
| Gabriel Machado da Ponte | Pacote `view` (`TelaPrincipal`) | Ligação da tela com o controller | Testes I01 a I03 | Evidências (prints) |
| Guilherme Almeida Soares | Pacote `persistence` (`Persistencia`, `PersistenciaArquivo`) | Integração de salvar e carregar | Testes S01, S02 | README |
| Rosana Maria Lima da Silva | `PlanejamentoController` | Ligação do controller com a persistência | Testes F01 a F03 | Roteiro de testes |
| Saulo Armando Silva de Freitas | `Main` e ajustes da interface (aba Resumo e mensagens de erro) | Execução completa pelas instruções do README | Testes V01 a V10 | Revisão do relatório e das referências |

## Uso de IA

Durante o desenvolvimento do projeto, utilizamos as ferramentas ChatGPT e Claude como apoio em algumas etapas do trabalho.

As ferramentas foram utilizadas para esclarecer dúvidas sobre Java e Programação Orientada a Objetos, auxiliar na compreensão de trechos de código, sugerir soluções para alguns problemas encontrados durante a implementação e ajudar na organização e revisão da documentação, como o README e o roteiro de testes.

As sugestões fornecidas pelas IAs foram analisadas e adaptadas pela equipe conforme as necessidades do projeto. A implementação e a integração das funcionalidades, a modelagem do sistema, a execução dos testes e a análise dos resultados ficaram sob responsabilidade dos integrantes do grupo.

## Fontes externas

SCHILDT, Herbert. Java para iniciantes: crie, compile e execute programas Java rapidamente. 6. ed. Porto Alegre: Bookman, 2015.

JANDL JUNIOR, Peter. Java Guia do Programador. 4. ed. São Paulo: Novatec, 2021.

ORACLE. Java Documentation. Disponível em: https://docs.oracle.com/en/java/