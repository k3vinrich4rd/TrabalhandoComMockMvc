# Trabalhando com MockMvc
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Testar o controller sem subir servidor: `FilmeControllerTest` com `MockMvc`
- `@MockBean` para simular `FilmesService`
- API simples de filmes (`FilmeController`, `FilmeModel`)

## Stack
- Java 11 · Spring Boot 2.7.4 · Spring Web · spring-mock-mvc · JUnit (vintage) · Lombok · Maven

## Como rodar
Não usa banco:
```bash
./mvnw test
```

## Por onde começar a ler
- [`src/test/java/com/example/mockMvc/controller/FilmeControllerTest.java`](src/test/java/com/example/mockMvc/controller/FilmeControllerTest.java) — testes com MockMvc
- [`src/main/java/com/example/mockMvc/controller/FilmeController.java`](src/main/java/com/example/mockMvc/controller/FilmeController.java) — controller testado
- [`src/main/java/com/example/mockMvc/service/FilmesService.java`](src/main/java/com/example/mockMvc/service/FilmesService.java) — service simulado

## O que eu faria diferente hoje
- Migrar para JUnit 5 puro (sem o engine vintage) e usar `@WebMvcTest` com `jsonPath` nas asserções.
- Testar também os casos de erro (404 e validação).
