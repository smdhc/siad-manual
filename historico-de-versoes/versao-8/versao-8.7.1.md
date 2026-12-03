# Versão 8.7.1

## Novas Funcionalidades

### Quantidade de Parcelas Pagas

Foi disponibilizado nos formulários de cadastro de Benefícios o atributo calculado “Quantidade de Parcelas Pagas”. Ao configurá-lo, é possível indicar os campos de data de início, desligamento e reativação; o sistema usa essas informações e o status do cadastro para calcular os meses pagos, exibindo o resultado sem armazená-lo. Para cadastros ativos, considera-se o período até hoje ou, quando houve desligamento e reativação, a soma dos períodos ativo; para cadastros não ativos, considera-se o período entre o início e o desligamento. Combinações inválidas ou intervalos inconsistentes não exibem valor.
