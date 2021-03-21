## QUEM SOMOS NÓS?

A FarmaFácil é uma empresa criada por Luca Hummel, Luca Yuki e Marcelo Coelho. O foco principal da FarmaFácil é desenvolver um sistema que acolherá farmácias pelo Brasil inteiro e disponibilizará essa plataforma para que os clientes comprem produtos que necessitam e estes serão entregues no endereço desejado. Pretendemos facilitar a venda de produtos farmacêuticos, facilitando tanto para o estabelecimento quanto para o cliente essa relação de compra e venda de produtos.

Como irá funcionar?
- O usuário cadastrado seleciona uma farmácia cadastrada na plataforma, depois de selecionada serão apresentados os produtos que aquele estabelecimento está vendendo. Após inserir todos os itens em seu carrinho o usuário finaliza o pedido, insere o endereço de entrega e realiza o pagamento. A farmácia, por sua vez, recebe o pedido e libera o pedido para um entregador que fará a entrega da compra no endereço escolhido pelo cliente.

Quem nós somos: 

**Luca Amelio Hummel **
- Sou apaixonado por inovação e novas tecnologias, estando em constante aprimoramento das minhas habilidades e atualização nesse mercado. Adepto das metodologias ágeis, busco a otimização do tempo para entrega de demandas. Tenho um bom relacionamento com as pessoas, promovendo um ambiente leve e amistoso.

** Luca Yuki Tsutsumi **
- Introduzido ao mundo da tecnologia desde cedo, minha admiração pelo mundo da inovação vem desde pequeno. Fiz o curso técnico em eletrotécnica no ensino médio onde me apaixonei pela programação em Arduino, e agora na graduação estou à procura de mais conhecimento sobre toda área da tecnologia de informação.

** Marcelo Henrique Lobascz Coelho **

- Iniciei minha vida acadêmica estudando engenharia mecânica, mas desde pequeno sempre gostei de tudo relacionado a software e hoje cursando sistemas de informação me vejo mais motivado a aprender sobre toda essa área. Costumo criar amizades por onde passo, aproveitar oportunidades que encontro pelo caminho e querendo deixar uma marca no mundo. 


## **PROCESSO DE NEGÓCIOS**

![FarmaFacil - DiaAtivi](https://user-images.githubusercontent.com/49925583/111386419-01943b80-868b-11eb-98c4-1cc335540606.PNG)


Vídeo explicando o processo de negócio: https://www.youtube.com/watch?v=2w9k0ZK74qo

## **MODELO DE NEGÓCIOS - DOMÍNIO**

![FarmaFacil - DiaDominio](https://user-images.githubusercontent.com/49925583/111919699-16e1df00-8a6a-11eb-8351-66ae0597484e.PNG)

Em nossa modelagem aplicamos o padrão de análise "Order and Shipment of a Product", como nosso negócio tem como base o delivery de produtos farmacêuticos  foi de extrema importância aplicarmos esse tipo de análise. Por meio deste padrão observamos que quando estamos trabalhando com delivery é essencial ter o status do pedido desde a realização até a entrega do mesmo, outro importante atributo foi o "código de pedido" que facilita para os estabelecimentos identificar cada pedido mais facilmente. Novamente, como nosso foco é delivery notamos que a localização do entregador durante todo o trajeto de transporte é importante para se ter ciência de onde o pedido está.

Portanto, o padrão de análise que utilizamos foi muito satisfatório e nos ajuda a entender como funciona um modelo de pedido e transporte de um produto.

## **CICLO DE VIDA DA ENTIDADE PEDIDO - DIAGRAMA DE ESTADO**

![FarmaFacil - DiaEstadoPedi](https://user-images.githubusercontent.com/49925583/111920162-48f44080-8a6c-11eb-80e1-99683ca048c4.PNG)

O time modelou o diagrama de estado da entidade "Pedido", concluímos que esta entidade possui estados como: Pendente, Confirmado, Em espera, Cancelado, Pago, Em preparo, Em transporte e Recebido. Todos esses estados ocorrem durante a realização do pedido até a sua entrega ao cliente.
