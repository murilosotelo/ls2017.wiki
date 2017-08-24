**(a) Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.**

**R:** cat -n <nomedoarquivo.extençãodoarquivo>


**(b) Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.**

**R:** find *.java -type f -exec wc -l {} + | sort -rn


**(c) Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.**

**R:** find caminhododiretório/*Teste.java -type f | wc -l


**(d) Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.**

**R:** find *.java -type f -exec grep -e main {} +

