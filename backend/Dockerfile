# Imagem da API (Render). Contexto de build: a pasta backend/
#   docker build -t financas-api backend
#   docker run --rm -p 8080:8080 -e ConnectionStrings__Financas="postgresql://..." financas-api
#
#   -t financas-api  nome da imagem
#   backend          "contexto": a pasta cujos ficheiros o Docker pode copiar (corre-se da raiz do repo)
#   --rm             apaga o contentor quando para
#   -p 8080:8080     porta do PC : porta dentro do contentor
#   -e NOME=valor    variável de ambiente; "__" equivale a ":" no appsettings
#                    (ConnectionStrings:Financas). Os segredos nunca ficam neste ficheiro.
#
# Duas fases (multi-stage): o SDK compila e publica; a imagem final só tem o runtime
# do ASP.NET. O SDK nunca chega a produção: imagem mais pequena e com menos superfície de ataque.
#
# Cada instrução cria uma camada em cache; se nada mudou até essa linha, o Docker não a repete.
# Por isso a ordem importa: primeiro o que muda pouco (.csproj), depois o que muda muito (código).

# ---- 1. Compilar ----
# Imagem oficial com o SDK do .NET 10 (bate certo com o net10.0 dos .csproj). "AS build" dá nome à fase.
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
# Pasta de trabalho dentro da imagem; os COPY e RUN seguintes são relativos a ela
WORKDIR /src

# Só a cadeia Api → Services → DAL: o restore fica em cache enquanto os .csproj não mudarem
# (mudar um controller não volta a descarregar os pacotes NuGet)
COPY src/Financas.DAL/Financas.DAL.csproj src/Financas.DAL/
COPY src/Financas.Services/Financas.Services.csproj src/Financas.Services/
COPY src/Financas.Api/Financas.Api.csproj src/Financas.Api/
RUN dotnet restore src/Financas.Api/Financas.Api.csproj

# Código-fonte da API e dependências (testes excluídos pelo .dockerignore)
COPY src/ src/
# -c Release: versão otimizada; --no-restore: os pacotes já vieram acima; -o: pasta que a fase 2 copia
RUN dotnet publish src/Financas.Api/Financas.Api.csproj \
    -c Release \
    --no-restore \
    -o /app/publish

# ---- 2. Imagem final ----
# Recomeça do zero, numa imagem só com o runtime do ASP.NET Core (corre, não compila)
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final

# O "hoje" da app é contado em Europe/Lisbon: garantir a base de dados de fusos horários
# (só instala o tzdata se o ficheiro de Lisboa faltar; apaga a lista do apt para não engordar a imagem)
RUN [ -e /usr/share/zoneinfo/Europe/Lisbon ] || \
    (apt-get update && apt-get install -y --no-install-recommends tzdata && rm -rf /var/lib/apt/lists/*)

WORKDIR /app
# --from=build: copia da fase 1 só o resultado do publish; o código-fonte e o SDK ficam para trás
COPY --from=build /app/publish .

# A API escuta na porta da variável PORT (o Render define-a); sem ela, 8080 — ver Program.cs (Kestrel)
# Production: usa o appsettings.json (não o Development) e esconde detalhes dos erros
ENV ASPNETCORE_ENVIRONMENT=Production \
    PORT=8080
# Só documenta a porta; quem a abre é o -p do docker run
EXPOSE 8080

# Sem privilégios de root: o utilizador "app" (APP_UID) já vem nas imagens oficiais do .NET.
# Se alguém explorar uma falha da API, não fica com poderes de administrador no contentor.
USER $APP_UID

# Comando que corre quando o contentor arranca (a DLL já compilada)
ENTRYPOINT ["dotnet", "Financas.Api.dll"]
