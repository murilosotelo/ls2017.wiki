**(a) Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.**

**R:** `cat -n <nomedoarquivo.extençãodoarquivo>`


**(b) Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.**

**R:** `find *.java -type f -exec wc -l {} + | sort -rn`


**(c) Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.**

**R:** `find caminhododiretório/*Teste.java -type f | wc -l`


**(d) Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.**

**R:** `find *.java -type f -exec grep -e main {} +`



_**Aula 03 - Atividades Supervisionadas (23/08)**_

(i) qual a função do comando history; 

**R:** `apresenta uma lista completa dos comandos previamente executados de forma enumerada.`

(ii) qual o utilitário empregado para exibir a documentação de determinado comando? 

**R:** `man <comando> ou <comando> --help`

(iii) qual a função do utilitário ou comando rsync?

**R:** `serve para copiar arquivos localmente de/para outro host. É muito utilizado para realizar backups. `

(iv) qual o comando para acompanhar as mudanças (acréscimos ao final) em um arquivo de texto, por exemplo, um arquivo de log?

**R:** `tails /etc/arquivodelog.log`
