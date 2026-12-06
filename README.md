# Controle Financeiro

Projeto acadêmico de Programação Orientada a Objetos, desenvolvido em grupo em Java. O programa permite registrar receitas e despesas e acompanhar o saldo de uma conta, pelo terminal ou por uma interface gráfica em Swing.

## O que dá para fazer

- Registrar receitas e despesas por categoria.
- Simular pagamentos via Pix, que descontam do saldo, e por cartão de crédito, que usam o limite disponível.
- Consultar o histórico, filtrar por categoria ou método de pagamento e ver os totais de receitas e despesas da sessão.

Os dados ficam em memória: ao fechar o programa, as movimentações são descartadas.

## Como rodar

Use um **JDK 17 ou superior**. Não é necessário instalar Maven, Gradle ou bibliotecas externas.

Na raiz do repositório, compile os arquivos (macOS, Linux ou Git Bash):

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src -name '*.java')
```

Para abrir a interface gráfica (requer um ambiente com janelas):

```bash
java -cp out frontEnd.UI
```

Para usar o menu no terminal:

```bash
java -cp out Main
```

Ao iniciar, informe o limite do cartão. Para experimentar, configure um limite de 50, registre uma receita de 100 e uma despesa de 20 via Pix. O saldo deve ficar em 80. Em seguida, tente registrar uma despesa de 90 via Pix ou de 60 no cartão para ver as mensagens de saldo ou limite insuficiente.

## Organização do código

- [`src/modelo`](src/modelo): conta, categorias, receitas e despesas.
- [`src/pagamento`](src/pagamento): interface comum de pagamento e implementações de Pix e cartão.
- [`src/excecoes`](src/excecoes): exceção de negócio lançada ao rejeitar um pagamento. Tanto o terminal quanto a interface gráfica capturam essa exceção para informar o motivo da recusa.

## Créditos

Projeto desenvolvido em grupo. Veja o [histórico de contribuições](https://github.com/Matheusgfsilva/POOControleFinanceiro/graphs/contributors). Entre as contribuições de Davi Malheiros estão a interface em Swing, os totais de receitas e despesas, o filtro por método de pagamento e o tratamento de entradas inválidas e pagamentos recusados no terminal.
