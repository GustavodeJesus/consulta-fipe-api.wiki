## Foram Utilizados os seguintes padrões de projeto:


### Factory

Devido ao fato de termos 3 tipos de veículos, (**Carro**, **Moto** e **Caminhão**), que são produtos de **Veículo**, foi utilizado o padrão Factory, para criar essas subclasses, de forma que caso tenhamos algum outro tipo de veículo podemos apenas adiciona-lo a regra de criação e ao Criador (Neste caso a **VehicleMakerSingleton.java**), que inclusive está usando um outro padrão.


    public class Car implements IVehicle {    
        private String value;
        private String brand;
        private String model;
        private int modelYear;
        private String fuelType;
        ...
    }

    public class Truck implements IVehicle {    
        private String value;
        private String brand;
        private String model;
        private int modelYear;
        private String fuelType;
        ...
    }

    public class Motorcycle implements IVehicle {    
        private String value;
        private String brand;
        private String model;
        private int modelYear;
        private String fuelType;
        ...
    }

    public class CarMaker implements IVehicleMaker {

        @Override
        public IVehicle makeVehicle(FipeVehicle vehicle) {
            return new Car(
                vehicle.getValue(),
                ...
        );
    }
    
    public class TruckMaker implements IVehicleMaker {

        @Override
        public IVehicle makeVehicle(FipeVehicle vehicle) {
            return new Truck(
                vehicle.getValue(),
                ...
        );
    }

    public class MotorcycleMaker implements IVehicleMaker {

        @Override
        public IVehicle makeVehicle(FipeVehicle vehicle) {
            return new Motorcycle(
                vehicle.getValue(),
                ...
        );
    }

    public static IVehicleMaker getInstance(int vehicleType) {
        return switch (vehicleType) {
            case CAR -> {
                if (carMaker == null) carMaker = new CarMaker();
                yield carMaker;
            }
            case MOTORCYCLE -> {
                if (motorcycleMaker == null) motorcycleMaker = new MotorcycleMaker();
                yield motorcycleMaker;
            }
            case TRUCK -> {
                if (truckMaker == null) truckMaker = new TruckMaker();
                yield truckMaker;
            }
            default -> throw new IllegalArgumentException("VehicleType not mapped");
        };
    }


### Builder

Para facilitar a construção de objetos de Veículos, foi criado um Builder, de forma que na utilização deste padrão, podemos passar somente os atributos que acharmos necessários.

    public class FipeVehicleBuilder {
        private final FipeVehicle fipeVehicle;

        public FipeVehicleBuilder() {
            fipeVehicle = new FipeVehicle();
        }

        public FipeVehicleBuilder withVehicleType(int vehicleType) {
            fipeVehicle.setVehicleType(vehicleType);
            return this;
        }
    
        public FipeVehicleBuilder withValue(String value) {
            fipeVehicle.setValue(value);
            return this;
        }
    
        public FipeVehicleBuilder withBrand(String brand) {
            fipeVehicle.setBrand(brand);
            return this;
        }
    
        public FipeVehicleBuilder withModel(String model) {
            fipeVehicle.setModel(model);
            return this;
        }
    
        public FipeVehicleBuilder withModelYear(int modelYear) {
            fipeVehicle.setModelYear(modelYear);
            return this;
        }
    
        public FipeVehicleBuilder withFuelType(String fuelType) {
            fipeVehicle.setFuelType(fuelType);
            return this;
        }
    
        public FipeVehicleBuilder withFipeCode(String fipeCode) {
            fipeVehicle.setFipeCode(fipeCode);
            return this;
        }
    
        public FipeVehicleBuilder withReferenceMonth(String referenceMonth) {
            fipeVehicle.setReferenceMonth(referenceMonth);
            return this;
        }
    
        public FipeVehicleBuilder withFuelTypeAbbreviation(String fuelTypeAbbreviation) {
            fipeVehicle.setFuelTypeAbbreviation(fuelTypeAbbreviation);
            return this;
        }
    
        public FipeVehicle build() {
            return fipeVehicle;
        }
    }   
    
    public FipeVehicle fromResponse(FipeVehicleResponse vehicleResponse) {
        return new FipeVehicleBuilder()
                .withVehicleType(vehicleResponse.getVehicleType())
                .withValue(vehicleResponse.getValue())
                .withBrand(vehicleResponse.getBrand())
                .withModel(vehicleResponse.getModel())
                .withModelYear(vehicleResponse.getModelYear())
                .withFuelType(vehicleResponse.getFuelType())
                .withFipeCode(vehicleResponse.getFipeCode())
                .withReferenceMonth(vehicleResponse.getReferenceMonth())
                .withFuelTypeAbbreviation(vehicleResponse.getFuelTypeAbbreviation())
                .build();
    }


### Proxy

A fim de otimizarmos e evitarmos de fazermos novamente a chamada de um serviço que foi chamado anteriormente, usamos o padrão Proxy, para aplicar uma regra de cache, do qual, caso a ultima request que lista as marcas de um tipo de veículo, o tipo de veículo seja o mesmo do anterior, devolvemos o valor persistido em cache, caso contrario, fazemos uma nova request, alimentamos o novo valor de cache e o devolvemos para a chamada.


    public class BrandDataSourceProxyCache implements IBrandDataSource {

        private static final Logger LOGGER = LoggerFactory.getLogger(BrandDataSourceProxyCache.class);
    
        IBrandDataSource dataSource;
    
        private List<BrandResponse> brandsSavedInCache = new ArrayList<>();
        private String vehicleTypeSavedInCache = "";
    
        public BrandDataSourceProxyCache(FipeApiClient apiClient) {
            this.dataSource = new BrandDataSourceRemote(apiClient);
        }
    
        @Override
        public List<BrandResponse> getBrands(String vehicleType) {
    
            if (brandsSavedInCache.isEmpty() || !vehicleType.equals(vehicleTypeSavedInCache)) {
                brandsSavedInCache = dataSource.getBrands(vehicleType);
                vehicleTypeSavedInCache = vehicleType;
                LOGGER.info("Requested api for vehicle type {}", vehicleTypeSavedInCache);
            }
    
            return brandsSavedInCache;
        }
    }
    
    public class BrandDataSourceRemote implements IBrandDataSource {

        private final FipeApiClient api;

        public BrandDataSourceRemote(FipeApiClient api) {
            this.api = api;
        }

        @Override
        public List<BrandResponse> getBrands(String vehicleType) {
            return api.getBrands(vehicleType);
        }
    }

    public List<Brand> getBrands(String vehicleType) {
        return dataSource
                .getBrands(vehicleType)
                .stream()
                .map(brandMapper::fromResponse)
                .toList();
    }
 
### Observer

Sempre que o cliente visualiza um veículo, temos um observador que fica atento a esta visualização, e grava em uma lista, para que quando solicitado a lista de veiculos visualizados, devolvemos mediante chamada.


    public class VehicleViewedSubject implements Subject {

        private List<Observer> observers;

        private IVehicle vehicle;
    
        public VehicleViewedSubject() {
            this.observers = new ArrayList<>();
        }
    
        @Override
        public void addObservers(Observer observer) {
            observers.add(observer);
        }
    
        @Override
        public void removeObservers(Observer observer) {
            observers.remove(observer);
        }
    
        @Override
        public void notifyObservers() {
            for (Observer observer : observers) {
                observer.update(vehicle);
            }
        }
    
        @Override
        public void setVehicle(IVehicle vehicle) {
            this.vehicle = vehicle;
            notifyObservers();
        }
    }

    public class VehicleObserver implements Observer {

        private static final Logger LOGGER = LoggerFactory.getLogger(VehicleObserver.class);
    
        private final VehiclesViewed vehiclesViewed;
    
        public VehicleObserver(VehiclesViewed vehiclesViewed) {
            this.vehiclesViewed = vehiclesViewed;
        }
    
        @Override
        public void update(IVehicle vehicle) {
            vehiclesViewed.addVehicle(vehicle);
            LOGGER.info("{} visualizado!", vehicle.getVehicleType());
        }
    }

    public IVehicle getVehicleByTypeAndBrandAndModelAndYear(
            String vehicleType,
            int brandId,
            int modelId,
            String modelYear) {

        ...

        if (vehicle != null) {
            vehicleViewedSubject.setVehicle(vehicle);
        }

        ...
    }


### Singleton

Para reutilizarmos a mesma instancia, dado que não há necessidade de criarmos novas instancias a cada chamada do método fabrica, criamos uma implementação adotando o padrão singleton

    public class VehicleMakerSingleton {
        private static IVehicleMaker truckMaker;
        private static IVehicleMaker carMaker;
        private static IVehicleMaker motorcycleMaker;

        private VehicleMakerSingleton() {

        }

        public static IVehicleMaker getInstance(int vehicleType) {
            return switch (vehicleType) {
                case CAR -> {
                    if (carMaker == null) carMaker = new CarMaker();
                    yield carMaker;
                }
                case MOTORCYCLE -> {
                    if (motorcycleMaker == null) motorcycleMaker = new MotorcycleMaker();
                    yield motorcycleMaker;
                }
                case TRUCK -> {
                    if (truckMaker == null) truckMaker = new TruckMaker();
                    yield truckMaker;
                }
                default -> throw new IllegalArgumentException("VehicleType not mapped");
            };
        }

        public static final int CAR = 1;
        public static final int MOTORCYCLE = 2;
        public static final int TRUCK = 3;
    }