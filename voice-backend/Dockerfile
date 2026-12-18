FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY voice-backend/AhooraVoice.csproj ./
RUN dotnet restore
COPY voice-backend/Program.cs ./
RUN dotnet publish -c Release -o /app --no-restore
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app ./
COPY voice-backend/preview.html ./wwwroot/index.html
COPY assets/js/chatbot.js ./wwwroot/chatbot.js
ENV ASPNETCORE_URLS=http://0.0.0.0:10000
EXPOSE 10000
USER app
ENTRYPOINT ["dotnet","AhooraVoice.dll"]