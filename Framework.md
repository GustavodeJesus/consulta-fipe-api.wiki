### Framework

Para a criação desta API, foi utilizado o Spring Boot Framework. A decisão de utilizar este framework, se dá pelos seguintes fatores:

Um ecossistema próprio, que prove dependências, tem um core que define bem as camadas de arquitetura utilizadas, um conjunto de bibliotecas que conversam bem entre si, dente outros pontos.


#### Por que utilizar o Spring Boot
No projeto é utilizado na construção de métodos que fazem a comunicação da api utilizando a arquitetura REST, criando uma ponte cliente-servidor.


#### Exemplo de Utilização do Spring
> por exemplo, ao solicitar a lista de marcas

    @GetMapping("/{vehicleType}/brands")
    public List<Brand> getBrandsByVehicleType(@PathVariable("vehicleType") String vehicleType) {
        return vehicleService.getBrands(vehicleType);
    }

Também possui uma forma bem amigável de se criar modulo de dependências, aplicando assim a Injeção de Dependência do projeto e a Inversão de Controle.

> Controle de Injecao de dependências com Beans do Spring Boot

    @Configuration
    public class InjectorModule {

        @Bean
        public IBrandMapper provideBrandMapper() {
            return new BrandMapper();
        }

        // demais dependencias
    }

#### Vantagens e Desvantagens

> Vantagens
* Injeção de dependências.
* Bibliotecas bem consolidadas que trabalham com dados, segurança, comunicação, cloud e etc.
* Curva de aprendizagem bem curta, principalmente pra quem ja vem do Java.

> Desvantagens
* Por se tratar de um framework, há uma certa dependência exclusiva do mesmo. Gerando um acoplamento do projeto, de forma que, caso necessário a mudança para um outro Framework, ela as vezes pode se tornar inviável.
