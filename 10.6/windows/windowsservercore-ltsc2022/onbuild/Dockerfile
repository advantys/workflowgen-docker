#escape=`
FROM advantys/workflowgen:10.6.1-win-ltsc2022

# Customization point for WorkflowGen's files, libraries and modules as well as
# web.config files.
ONBUILD COPY [ "inetpub/wwwroot", "C:/inetpub/wwwroot" ]
# COPY uses the destination directory's inherited ACL for the new web.config.
ONBUILD RUN icacls 'C:\Inetpub\wwwroot\wfgen\web.config' /grant:r '*S-1-5-32-568:(M)' | Out-Null; `
    if ($LASTEXITCODE -ne 0) { throw 'Failed to set IIS permissions on the customized web.config.' }
# Customization point for WorkflowGen's Windows Services
ONBUILD COPY [ "Program Files/Advantys/WorkflowGen", "C:/Program Files/Advantys/WorkflowGen" ]
