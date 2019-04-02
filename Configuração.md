# Acesse a seção Lojas -> Configuração -> Vendas -> Configurações de Entrega
Configure o endereço de origem, ele será utilizado para gerar as etiquetas e calcular o frete.

# Acesse a seção Lojas -> Configuração -> Vendas -> Métodos de entrega
Preencha todas as opções, os campos são auto explicativos. Os campos com regras são explicados abaixo:

## Dias de acréscimo para entrega
Será adicionado ao prazo de entrega. Deve ser utilizado para colocar o tempo de preparo da encomenda. Caso tenha algum produto específico que tem um prazo diferente, você pode mapear o atributo e definir o prazo diretamente no produto. O calculo vai adicionar o maior valor entre os dois.

## Elegível a frete grátis
Habilita a possibilidade de dar frete grátis caso alguma regra de carrinho seja criada.

## Entrega Gratuita
Metodo de entrega utilizado caso a regra de frete grátis seja aplicada

## Fallback do metodo de entrega gratuita
Caso o metodo de entrega gratuita não esteja disponível, o modulo irá utilizar este como fallback

## Agência Jadlog
Agência onde o produto vai despachado

# Regra de frete grátis
Para utilizar o frete grátis, é preciso criar uma regra de preço de carrinho. Por exemplo com as condições abaixo:

Subtotal  igual ou maior que  149,99

Estado da Entrega  é  São Paulo

Aplicar ao Valor da Entrega - Sim

Frete Grátis - Para entrega com itens correspondentes