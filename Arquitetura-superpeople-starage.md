## Arquitetura

Para esse projeto usaremos uma arquitetura em camadas com cada camada, onde cada camada será responsável por uma função do software, a seguir detalharemos melhor estas camadas.

### Camada de API (controller)
Esta camada deve conter apenas objetos referentes a exposição das API's do sistema. 

### Camada de serviço (services)
Esta camada será responsável por englobar todas as regra de negocio e servirá de predecessora para o acesso aos dados, sendo assim a camada de API sempre estará em contato com ela.

### Camada de repositórios (repositories)
Esta camada conterá o acesso ao banco de dados.

## Frameworks e Ferramentas
A seguir serão mostrados os frameworks e ferramentas que serão usados para a criação do projeto.

### Spring
Neste projeto usaremos o spring como base, usando não como o springboot, como spring data, entre outros.

### MapoStruct
Esse framework será usado para facilitar a conversão de objetos entre distintas camadas proporcionando assim um maior desacoplamento entre elas.

### Swagger
Utilizado para prover documentação das API's

### H2
Banco de dados embarcado para facilitar o desenvolvimento.


## Desenho arquitetural

Aqui temos uma desenho simplificado de como se comportara a arquitetura

![image](https://user-images.githubusercontent.com/2912330/234732364-b2339211-3350-44b2-8626-38e66699c8e0.png)


Agora apresentaremos um desenho mais detalhado de como será a arquitetura para os 2 principais domínios da aplicação (super people e super power)

### Super people
![superpeople-C3-LEVEL drawio](https://user-images.githubusercontent.com/2912330/234734045-3d31f17a-cab9-4ee9-ab5a-0dfd5db82ea8.png)

