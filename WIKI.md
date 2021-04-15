## QUEM SOMOS NÓS?

A FarmaFácil é uma empresa criada por Luca Hummel, Luca Yuki e Marcelo Coelho e possui o objetivo de facilitar o delivery de produtos farmacêuticos. O foco principal da FarmaFácil é desenvolver um sistema que acolherá farmácias pelo Brasil inteiro e disponibilizará essa plataforma para que os clientes comprem produtos que necessitam utilizando cartão de crédito e estes serão entregues no endereço desejado. Além de conectar o cliente e a farmácia também conectaremos o entregador ao estabelecimento, facilitando a procura e escolha desses profissionais.

Pretendemos facilitar a venda de produtos farmacêuticos, agilizando e melhorando tanto para o estabelecimento quanto para o cliente essa relação de compra e venda de produtos.

Quem nós somos: 

**Luca Amelio Hummel **
- Sou apaixonado por inovação e novas tecnologias, estando em constante aprimoramento das minhas habilidades e atualização nesse mercado. Adepto das metodologias ágeis, busco a otimização do tempo para entrega de demandas. Tenho um bom relacionamento com as pessoas, promovendo um ambiente leve e amistoso.

** Luca Yuki Tsutsumi **
- Introduzido ao mundo da tecnologia desde cedo, minha admiração pelo mundo da inovação vem desde pequeno. Fiz o curso técnico em eletrotécnica no ensino médio onde me apaixonei pela programação em Arduino, e agora na graduação estou à procura de mais conhecimento sobre toda área da tecnologia de informação.

** Marcelo Henrique Lobascz Coelho **

- Iniciei minha vida acadêmica estudando engenharia mecânica, mas desde pequeno sempre gostei de tudo relacionado a software e hoje cursando sistemas de informação me vejo mais motivado a aprender sobre toda essa área. Costumo criar amizades por onde passo, aproveitar oportunidades que encontro pelo caminho e querendo deixar uma marca no mundo. 


## **PROCESSO DE NEGÓCIOS**

![FarmaFacil - DiaAtivi](https://user-images.githubusercontent.com/49925583/112651420-2165f500-8e2b-11eb-9aa4-6c2a32cdf40f.PNG)


Vídeo explicando o processo de negócio: https://youtu.be/L73zSXdb1co

## **MODELO DE NEGÓCIOS - DOMÍNIO**

![FarmaFacil - DiaDominio](https://user-images.githubusercontent.com/49925583/114578760-9327a680-9c53-11eb-8e5f-0294a8a4e578.PNG)

Em nossa modelagem aplicamos o padrão de análise "Order and Shipment of a Product", como nosso negócio tem como base o delivery de produtos farmacêuticos  foi de extrema importância aplicarmos esse tipo de análise. Por meio deste padrão observamos que quando estamos trabalhando com delivery é essencial ter o status do pedido desde a realização até a entrega do mesmo e a localização do entregador durante todo o trajeto de transporte também é importante para se ter ciência de onde o pedido está.

Portanto, o padrão de análise que utilizamos foi muito satisfatório e nos ajudou a entender como funciona um modelo de pedido e transporte de um produto.

## **CICLO DE VIDA DA ENTIDADE PEDIDO - DIAGRAMA DE ESTADO**

![FarmaFacil - DiaEstadoPedi](https://user-images.githubusercontent.com/49925583/112651419-2165f500-8e2b-11eb-88ac-0e60ac87ce7d.PNG)

O time modelou o diagrama de estado da entidade "Pedido", concluímos que esta entidade possui estados como: Pendente, Confirmado, Aguardando pagamento, Cancelado, Pago, Em preparo, Aguardando retirada, Em transporte, Recebido, Esperando avaliação e avaliado. Todos esses estados ocorrem durante a realização do pedido até a sua entrega ao cliente.
