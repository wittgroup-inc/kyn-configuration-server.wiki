File Name : ApplicationStartup.bat

@echo off
echo Starting Jar . CENTRSL SERVER...
start "" java -jar "D:\Runnable-Build-jars\1-kyn-central-server-0.0.1-SNAPSHOT.jar"
timeout /t 30 /nobreak

echo Starting Jar Configration Server...
start "" java -jar "D:\Runnable-Build-jars\2-kyn-configuration-server-0.0.1-SNAPSHOT.jar"
timeout /t 30 /nobreak

echo Starting Jar Authorization Server...
start "" java -jar "D:\Runnable-Build-jars\3-kyn-authorization-server-0.0.1-SNAPSHOT.jar"
timeout /t 30 /nobreak

echo Starting Jar Gateway Server...
start "" java -jar "D:\Runnable-Build-jars\4-kyn-service-gateway-0.0.1-SNAPSHOT.jar"
timeout /t 30 /nobreak

echo All JARs started.