# escape=`
FROM mcr.microsoft.com/dotnet/framework/aspnet:4.8.1-windowsservercore-ltsc2022

SHELL [ "powershell", "-Command", "$ErrorActionPreference = 'Stop';", "$ProgressPreference = 'SilentlyContinue';" ]
ARG CERTIFICATE_REFRESH=10.6.1
COPY .\update-windows-certificates.ps1 C:\update-windows-certificates.ps1
RUN Write-Host ('Certificate refresh: {0}' -f $env:CERTIFICATE_REFRESH); `
    & C:\update-windows-certificates.ps1

# Install required authentication methods
RUN Enable-WindowsOptionalFeature -Online -FeatureName IIS-WindowsAuthentication -Verbose; `
    Enable-WindowsOptionalFeature -Online -FeatureName IIS-BasicAuthentication -Verbose;

ARG NODE_VERSION=24.24.0
ARG NODE_SHA256=50f26ad6f4edf20c2e85800d344addc9c8173b174c2920cb926d4514282622c6

# Install NodeJS
RUN [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; `
    Invoke-WebRequest `
        -Uri ('https://nodejs.org/dist/v{0}/node-v{0}-x64.msi' -f $env:NODE_VERSION) `
        -OutFile C:\node.msi `
        -Verbose; `
    if ((Get-FileHash C:\node.msi -Algorithm SHA256).Hash -ne $env:NODE_SHA256.ToUpper()) { `
        Write-Error 'Hash string does not match the one of the downloaded package.'; `
    }`
    Start-Process -FilePath C:\node.msi -Wait -Verbose; `
    Remove-Item -Path C:\node.msi -Force -Verbose

ENV IISNODE_VERSION=0.2.26

# Install iisnode and IISCors
RUN [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; `
    Invoke-WebRequest `
        -Uri ('https://github.com/azure/iisnode/releases/download/v{0}/iisnode-full-v{0}-x64.msi' -f $env:IISNODE_VERSION) `
        -OutFile C:\iisnode.msi `
        -Verbose; `
    Start-Process -FilePath C:\iisnode.msi -Wait -Verbose; `
    Start-Sleep -Seconds 30 -Verbose; `
    Invoke-WebRequest `
        -Uri 'https://download.microsoft.com/download/2/F/2/2F259559-FC43-4B2C-B53F-DED3E9950912/IISCORS_amd64.msi' `
        -OutFile C:\iiscors.msi `
        -Verbose; `
    Start-Process -FilePath C:\iiscors.msi -Wait -Verbose; `
    Start-Sleep -Seconds 30 -Verbose; `
    Invoke-WebRequest `
        -Uri 'https://download.microsoft.com/download/1/2/8/128E2E22-C1B9-44A4-BE2A-5859ED1D4592/rewrite_amd64_en-US.msi' `
        -OutFile C:\rewrite.msi `
        -Verbose; `
    Start-Process -FilePath C:\rewrite.msi -Wait -Verbose; `
    Start-Sleep -Seconds 30 -Verbose; `
    Remove-Item C:\rewrite.msi, C:\iisnode.msi, C:\iiscors.msi -Force -Verbose;

RUN [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; `
    Invoke-WebRequest `
        -Uri 'https://github.com/advantys/workflowgen-releases/releases/download/10.6.1/manual.zip' `
        -OutFile C:\manual.zip; `
    Write-Host 'Extracting manual.zip...'; `
    New-Item C:\manual -ItemType Directory | Out-Null; `
    tar -xf C:\manual.zip -C C:\manual; `
    Write-Host 'done'; `
    Join-Path 'C:\manual' 'Inetpub' | Copy-Item -Destination C:\ -Recurse -Force; `
    Join-Path 'C:\manual' 'Program Files' | Copy-Item -Destination C:\ -Recurse -Force; `
    Remove-Item C:\manual -Recurse -Force -ErrorAction SilentlyContinue; `
    Remove-Item C:\manual.zip -Force -ErrorAction SilentlyContinue

RUN Import-Module IISAdministration; `
    # App_Data and wfapps are moved to C:\wfgen\setup because it can be confusing
    # to leave them in C:\inetpub\wwwroot\wfgen because they are only used with volumes
    # in this image.
    if (-not (Test-Path C:\wfgen\setup)) { `
        New-Item C:\wfgen\setup -Type Directory -Force; `
    } `
    Move-Item `
        -Path C:\inetpub\wwwroot\wfgen\App_Data `
        -Destination C:\wfgen\setup; `
    Move-Item `
        -Path C:\inetpub\wwwroot\wfgen\wfapps `
        -Destination C:\wfgen\setup; `
    Rename-Item C:\wfgen\setup\App_data -NewName 'appdata'; `
    # Trace directory
    'C:\wfgen\trace\engine', 'C:\wfgen\trace\dir_sync', 'C:\wfgen\trace\nodejs', 'C:\wfgen\trace\web_apps' `
        | ForEach-Object { `
            New-Item $_ -Type Directory -Force; `
        };  `
    icacls 'C:\wfgen\trace' /T /inheritance:e /grant:r 'IIS_IUSRS:(OI)(CI)M' | Out-Null; `
    # Grant read access to application files and scope the remaining write permissions.
    $webRoot = 'C:\Inetpub\wwwroot\wfgen'; `
    $setIisAccess = { `
        param([string]$Path, [string]$Rights, [string[]]$Options); `
        icacls $Path @Options ('*S-1-5-32-568:{0}' -f $Rights) | Out-Null; `
        if ($LASTEXITCODE -ne 0) { throw ('Failed to set IIS permissions on {0}.' -f $Path) }; `
    }; `
    & $setIisAccess $webRoot '(OI)(CI)RX' @('/T', '/inheritance:e', '/grant:r'); `
    # ASP.NET creates a temporary file beside web.config to save application settings.
    & $setIisAccess $webRoot '(WD)' @('/grant'); `
    & $setIisAccess (Join-Path $webRoot 'web.config') '(M)' @('/grant:r'); `
    foreach ($nodeApp in @('auth', 'graphql', 'hooks', 'mcp', 'scim')) { `
        $appPath = Join-Path $webRoot $nodeApp; `
        if (Test-Path -LiteralPath $appPath -PathType Container) { `
            $logPath = Join-Path $appPath 'iisnode'; `
            $null = New-Item -Path $logPath -ItemType Directory -Force; `
            & $setIisAccess $logPath '(OI)(CI)M' @('/grant:r'); `
        } `
    } `
    # Install WorkflowGen's Windows Services
    &('{0}\Microsoft.NET\Framework64\v4.0.30319\InstallUtil.exe' -f $env:windir) /i 'C:\Program Files\Advantys\WorkflowGen\Services\Bin\WfgDirectoriesSyncService.exe'; `
    &('{0}\Microsoft.NET\Framework64\v4.0.30319\InstallUtil.exe' -f $env:windir) /i 'C:\Program Files\Advantys\WorkflowGen\Services\Bin\WfgWorkflowEngineService.exe'; `
    Remove-WebSite -Name 'Default Web Site' -Verbose; `
    # Creating a new IIS website
    New-IISSite `
        -Name 'wfgenroot' `
        -PhysicalPath C:\inetpub\wwwroot `
        -BindingInformation '*:80:' `
        -Verbose; `
    # Creating web applications in IIS
    'IIS:\Sites\wfgenroot\wfgen', 'IIS:\Sites\wfgenroot\wfgen\ws', 'IIS:\Sites\wfgenroot\wfgen\graphql', 'IIS:\Sites\wfgenroot\wfgen\hooks', 'IIS:\Sites\wfgenroot\wfgen\auth', 'IIS:\Sites\wfgenroot\wfgen\scim', 'IIS:\Sites\wfgenroot\wfgen\mcp' | `
        ForEach-Object { ConvertTo-WebApplication $_ -Verbose; }; `
    # Setting the authentication type of the website
    Set-WebConfiguration system.web/authentication 'IIS:\Sites\wfgenroot' `
        -Value @{mode='Windows'} `
        -Verbose; `
    Set-WebConfigurationProperty `
        -Filter /system.webServer/security/authentication/anonymousAuthentication `
        -Name enabled `
        -Value true `
        -PSPath 'IIS:\Sites\wfgenroot\wfgen' `
        -Verbose; `
    # Setting log output of IIS to a single file at a time
    Set-WebConfigurationProperty system.applicationHost/log `
        -Name centralLogFileMode `
        -Value CentralW3C `
        -PSPath 'MACHINE/WEBROOT/APPHOST'; `
    # 4GB is the highest value allowed
    Set-WebConfigurationProperty system.applicationHost/log/centralW3CLogFile `
        -Name truncateSize `
        -Value 4294967295 `
        -PSPath 'MACHINE/WEBROOT/APPHOST'; `
    Set-WebConfigurationProperty system.applicationHost/log/centralW3CLogFile `
        -Name period `
        -Value MaxSize `
        -PSPath 'MACHINE/WEBROOT/APPHOST'; `
    Set-WebConfigurationProperty system.applicationHost/log/centralW3CLogFile `
        -Name directory `
        -Value C:\iislog `
        -PSPath 'MACHINE/WEBROOT/APPHOST';

COPY .\healthcheck.ps1 C:\
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 `
    CMD [ "powershell", "C:\\healthcheck.ps1" ]

# Deactivated because of an issue when mounting using the --mount parameter.
# https://github.com/moby/moby/issues/39577
# VOLUME [ `
#     "C:\\wfgen\\licenses", `
#     "C:\\wfgen\\data" `
# ]
EXPOSE 80
ENV WFGEN_VERSION=10.6.1

COPY .\docker-entrypoint.ps1 `
    .\set-state.ps1 `
    .\monitor-services.ps1 `
    .\Utils.psm1 `
    .\Const.psm1 `
    .\Auth.psm1 `
    C:\
ENTRYPOINT C:\docker-entrypoint.ps1
