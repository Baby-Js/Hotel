# Hotel Manager — gestão hoteleira

Projeto acadêmico em C# voltado à prática de organização de aplicações e gestão de hotel.

## Estrutura

| Caminho | Função |
| --- | --- |
| Data/ | Camada de acesso a dados |
| Models/ | Modelos do domínio |
| Services/ | Regras de negócio e serviços |
| UI/ | Interface da aplicação |
| Program.cs | Ponto de entrada |
| HotelManager.csproj | Projeto .NET |

## Execução local

Instale a versão do SDK .NET indicada em `HotelManager.csproj`. Revise a configuração da camada de dados e as dependências antes de tentar executar:

```bash
dotnet restore HotelManager.csproj
dotnet run --project HotelManager.csproj
```

Este repositório contém artefatos de compilação (`bin/` e `obj/`). A limpeza desses arquivos e a adição de um .gitignore são recomendações de manutenção, não mudanças já realizadas.

## Projeto relacionado

[Hotel com Automação](https://github.com/Baby-Js/HotelComAutomacao) explora gestão hoteleira com testes automatizados de integração.

Estado: projeto de estudo, execução ainda não validada.
