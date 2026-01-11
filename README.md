## Instalando Sonicwall NetExtender no Manjaro Linux

Instalando java (dependência interface gráfica GUI).
```shell
sudo pacman -S jre-openjdk
```

Baixando TarBall do Sonicwall NetExtender
```shell
cd /tmp && wget https://software.sonicwall.com/NetExtender/NetExtender-linux-amd64-10.3.0-21.tar.gz
```
Extraindo o Tarball
```shell
tar -zxf NetExtender.tgz
```

Entrando no diretório extraido.
```shell
cd netextender
```

Rodar o script install.sh com sudo.
```shell
sudo ./install.sh
```

Você verá algo como isso, caso a instalação for bem sucedida.
![Sonicwall Install Successfully](Sonicwall-Install-Successfully.png)

Depois basta procurar pelo aplicativo no seu sistema
![SonicWall Application](SonicWall-Application.png)

Ou conectar via terminal
```shell
netExtender -u <username> -p <password> -d <domain> <server_address>:<port>
```

## Referência

- [SonicWall - How to Install latest NetExtender version in a Linux Operating System by Terminal](https://www.sonicwall.com/support/knowledge-base/how-to-install-latest-netextender-version-in-a-linux-operating-system-by-terminal/kA1VN0000000Fs60AE)
