# Pin to a supported Ubuntu LTS tag so platform package feeds stay available.
# Avoids: (1) stale RC builds in dotnet:1-X.0, (2) Yarn APT source signing bug,
#         (3) unsupported interim Ubuntu feeds for Azure CLI / Docker packages.
FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# Restore NuGet XML docs for richer IntelliSense tooltips.
ENV NUGET_XMLDOC_MODE=
