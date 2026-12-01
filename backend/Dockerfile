# Imagem da API (Render). Contexto de build: a pasta backend/
#   docker build -t financas-api backend
#   docker run --rm -p 8080:8080 -e ConnectionStrings__Financas="postgresql://..." financas-api
#
# Duas fases: o SDK compila e publica; a imagem final só tem o runtime do ASP.NET (mais pequena).

# ---- 1. Compilar ----
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Só a cadeia Api → Services → DAL: o restore fica em cache enquanto os .csproj não mudarem
COPY src/Financas.DAL/Financas.DAL.csproj src/Financas.DAL/
COPY src/Financas.Services/Financas.Services.csproj src/Financas.Services/
COPY src/Financas.Api/Financas.Api.csproj src/Financas.Api/
RUN dotnet restore src/Financas.Api/Financas.Api.csproj

# Código-fonte da API e dependências (testes excluídos pelo .dockerignore)
COPY src/ src/
RUN dotnet publish src/Financas.Api/Financas.Api.csproj \
    -c Release \
    --no-restore \
    -o /app/publish

# ---- 2. Imagem final ----
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final

# O "hoje" da app é contado em Europe/Lisbon: garantir a base de dados de fusos horários
RUN [ -e /usr/share/zoneinfo/Europe/Lisbon ] || \
    (apt-get update && apt-get install -y --no-install-recommends tzdata && rm -rf /var/lib/apt/lists/*)

WORKDIR /app
COPY --from=build /app/publish .

# A API escuta na porta da variável PORT (o Render define-a); sem ela, 8080 — ver Program.cs (Kestrel)
ENV ASPNETCORE_ENVIRONMENT=Production \
    PORT=8080
EXPOSE 8080

# Sem privilégios de root: o utilizador "app" (APP_UID) já vem nas imagens oficiais do .NET
USER $APP_UID

ENTRYPOINT ["dotnet", "Financas.Api.dll"]