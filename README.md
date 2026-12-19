# GitHub Actions · Variáveis de ambiente

Exemplo mínimo para acompanhar como o GitHub Actions entrega uma variável de ambiente a uma etapa Bash. Todo o exemplo fica no [workflow CI](.github/workflows/test_secrets.yml).

## Como ler o exemplo

| Trecho | Função |
| --- | --- |
| `on` | Define os eventos de push e pull request em `main`, a fila de integração e a execução manual |
| `runs-on` | Seleciona o ambiente Ubuntu do job |
| `actions/checkout` | Disponibiliza o conteúdo do repositório no ambiente de execução |
| `env` | Passa o valor configurado ao processo da etapa |

## Verificação

O repositório dispensa instalação local. Na aba **Actions**, escolha uma execução de **CI** e confira o evento de origem, o commit e o resultado das etapas.

> [!IMPORTANT]
> A etapa Bash inclui uma impressão do valor recebido. Use apenas dados fictícios no exemplo. Para trabalhar com segredos reais, remova essa impressão e valide somente se a variável foi definida.
