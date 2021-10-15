Depois de duas semanas buscando na internet , encontrando sugestões vazias, e quase em opções , resolvi investigar o porque da mensagem de erro . Tomei com princípio  o meu código:
from kivymd.uix.picker import MDDatePicker

O programa está rodando sem problemas no computador, abrindo o calendário sem nenhum problema, estou usando o google colab para compilar e obter um .apk , compilava sem problemas, mas ao abrir o app no celular, crash.
Ai resolvi baixar o Kivymd que uso no bloco requirements (https://github.com/kivymd/KivyMD/archive/master.zip).
Abri a pasta e tudo estava lá bem direitinho, fechei tudo e num relance de olho notei uma sutil diferença :
A pasta do MDDatePicker no arquivo zip era diferente da instalada no python local, uma simples letara s
kivymd.uix.pickers , eureca , a solução é :

para rodar no computador use :
from kivymd.uix.picker import MDDatePicker

para compilar do google colab use:
from kivymd.uix.pickers import MDDatePicker

simples assim
e vai funcionadr para o MDTimePicker e MDCollorPicker

agora, economize as duas semanas que levei para resolver.
Bom trabalho.

