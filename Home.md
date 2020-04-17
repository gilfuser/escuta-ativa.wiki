# Welcome to the escuta-ativa wiki!

Vou começar aqui a escrever um rascunho de wiki explicando como reproduzir o projeto.
Isso porque estou fazendo algo parecido e creio ser uma boa forma de percorrer os passos necessários para compartilhar e registrar o que fizemos.

Num segundo momento organizo tudo isso e deixo mais amigável à leitura e consulta.

## Dependências

### Arduino
Instalar IDE do Arduino https://www.arduino.cc/

#### Configurar seu Arduino IDE

Em Arquivo/Preferências vá em *URLs adicionais de Gerenciadores de Placas:* e insira a URL abaixo
`http://arduino.esp8266.com/stable/package_esp8266com_index.json`

Em Ferramentas/Placas/Gerenciador de Placas busque por `ESP8266` e instale `ESP8266 Community`

Em Ferramentas/Placas selecione NodeMCU_xxxxxxxxx


#### Adicionar board

#### Bibliotecas

##### OSC
https://github.com/CNMAT/OSC
WiFi
Adafuit_Neopixel
Copiar do repositorio para a pasta de bibliotecas
I2Cdev
I2Cdevlib-MPU5060


Drivers: 
node mcu

### SuperCollider

https://supercollider.github.io/download

#### Instalação dos Quarks (Menu: Language > Quarks)
	- Arduino
	- Modality Toolkit
	- adclib

### Processing Modo Python
https://abav.lugaralgum.com/como-instalar-o-processing-modo-python/

#### Bibliotecas
OSCP5 

---

## Arduino Stuff

Se você instalar o Arduino IDE e nunca tiver feito isso antes, execute o script que está na pasta do Arduino: `arduino-linux-setup.sh`. Você só tem que fazer isso uma vez.
