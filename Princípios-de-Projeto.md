### Principios de projeto

Foram adotados os seguintes principios:

* **Responsabilidade Única**, o código abaixo faz somente o mapeamento de um objeto para um outro novo objeto:

    public class ModelMapper implements IModelMapper {
        @Override
        public Model fromResponse(ModelResponse modelResponse) {
            return new Model(
                    modelResponse.getCode(),
                    modelResponse.getName()
            );
        }
    }


