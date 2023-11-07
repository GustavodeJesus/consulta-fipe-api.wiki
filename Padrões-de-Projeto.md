## Foram Utilizados os seguintes padrões de projeto:


### Factory

Devido ao fato de termos 3 tipos de veículos, (**Carro**, **Moto** e **Caminhão**), que são produtos de **Veículo**, foi utilizado o padrão Factory, para criar essas subclasses, de forma que caso tenhamos algum outro tipo de veículo podemos apenas adiciona-lo a regra de criação e ao Criador (Neste caso a **VehicleMakerSingleton.java**), que inclusive está usando um outro padrão.

![Factory](https://github.com/GustavodeJesus/consulta-fipe-api/assets/23300854/afd83b79-1323-44c8-8519-8c81244f2942)
