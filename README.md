# Aplica-o-hands-on

Para te ajudar a começar com um projeto hands-on de DevOps usando o Azure DevOps, aqui estão alguns exemplos de códigos e configurações necessárias. 

# 1. Criar um Pipeline de CI/CD com Azure YAML

# Exemplo de `azure-pipelines.yml` para CI/CD

```yaml
trigger:
- main  # ou o branch que você deseja monitorar

pool:
  vmImage: 'ubuntu-latest'  # Imagem da VM que será usada

steps:
- task: DotNetCoreCLI@2
  inputs:
    command: 'restore'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  inputs:
    command: 'build'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  inputs:
    command: 'test'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  inputs:
    command: 'publish'
    publishableProject: '**/*.csproj'
    publishDirectory: '$(Build.ArtifactStagingDirectory)/publish'

- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: '$(Build.ArtifactStagingDirectory)/publish'
    ArtifactName: 'drop'
```

# 2. Criar um arquivo Dockerfile

Se você deseja usar contêineres Docker, aqui está um exemplo de `Dockerfile`:

```dockerfile
# Use a imagem base do .NET Core
FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /src
COPY ["MeuProjeto/MyProjeto.csproj", "MeuProjeto/"]
RUN dotnet restore "MeuProjeto/MyProjeto.csproj"
COPY . .
WORKDIR "/src/MeuProjeto"
RUN dotnet build "MyProjeto.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "MyProjeto.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "MyProjeto.dll"]
```

# 3. Scripts de Infraestrutura como Código (IaC) com Bicep

# Exemplo de arquivo Bicep para criar um recurso de App Service

```bicep
param appServiceName string
param location string = resourceGroup().location

resource appService 'Microsoft.Web/sites@2021-01-15' = {
  name: appServiceName
  location: location
  kind: 'app'
  properties: {
    serverFarmId: serverFarm.id
  }
}

resource serverFarm 'Microsoft.Web/serverfarms@2021-01-15' = {
  name: '${appServiceName}-plan'
  location: location
  sku: {
    Tier: 'Standard'
    Name: 'S1'
    Capacity: 1
  }
}
```

# 4. Exemplo de configuração de Azure Monitor

Para configurar o Azure Monitor, você deve usar o SDK para incluir monitoramento na sua aplicação. Aqui está um exemplo em C#:

```csharp
using Microsoft.ApplicationInsights;
using Microsoft.ApplicationInsights.Extensibility;

public class Program
{
    private static TelemetryClient _telemetryClient;

    public static void Main(string[] args)
    {
        TelemetryConfiguration configuration = TelemetryConfiguration.CreateDefault();
        configuration.InstrumentationKey = "SUA_INSTRUÇÃO_CHAVE_AQUI";
        _telemetryClient = new TelemetryClient(configuration);

        _telemetryClient.TrackEvent("Aplicação Iniciada");
        // Mais lógica do seu aplicativo...
    }
}
```

Esses códigos são o ponto de partida para implementar um fluxo de trabalho de CI/CD e monitoramento no Azure DevOps.
