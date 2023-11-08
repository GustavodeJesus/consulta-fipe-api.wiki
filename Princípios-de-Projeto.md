### Principios de projeto

Foram adotados os seguintes principios:

> **Responsabilidade Única**, o código abaixo faz somente o mapeamento de um objeto para um outro novo objeto:



    public class ModelMapper implements IModelMapper {
        @Override
        public Model fromResponse(ModelResponse modelResponse) {
            return new Model(
                    modelResponse.getCode(),
                    modelResponse.getName()
            );
        }
    }

> **Inversão de dependencia**, o primeiro snippet abaixo, passa via construtor apenas a Interface IModelMapper, de forma que a responsabilidade de prover a dependencia que a VehicleService precisa nao fique interna e acoplada a ela. Já no segundo snippet, podemos ver que utilizando do gerenciamento de dependências do spring, podemos prover essa dependencia que o VehicleService precisa.

    public VehicleService(
       ...
        IModelMapper modelMapper,
       ...) {
        ...
        this.modelMapper = modelMapper;
       ...
    }


    @Configuration
    public class InjectorModule {

        ...

        @Bean
        public IModelMapper provideModelMapper() {
            return new ModelMapper();
        }
    
        ...
    }


> **Segregação de Interface**, na TruckMaker, temos um método a mais que precisamos implementar, e que é restrito a ela, então fizemos a extensão da interface de forma que a segregação da interface seja respeitada

    public interface ITruckMaker extends IVehicleMaker {
        void printLog();
    }


    public class TruckMaker implements ITruckMaker {

        private static final Logger LOGGER = LoggerFactory.getLogger(TruckMaker.class);


        @Override
        public IVehicle makeVehicle(FipeVehicle vehicle) {
            return new Truck(
                    vehicle.getValue(),
                    vehicle.getBrand(),
                    vehicle.getModel(),
                    vehicle.getModelYear(),
                    vehicle.getFuelType(),
                    vehicle.getFipeCode(),
                    vehicle.getReferenceMonth(),
                    vehicle.getFuelTypeAbbreviation()
            );
        }
    
        @Override
        public void printLog() {
            LOGGER.info(TruckMaker.class.getSimpleName());
        }
    }



